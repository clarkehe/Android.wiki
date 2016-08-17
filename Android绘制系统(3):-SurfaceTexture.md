SurfaceTexture是绘制系统中另一个比较重要的概念。前面我们说过Surface，本质就是一个帧数据生产者（有一个bufferProducer的引用），是OpenGL窗口的一个实现（从ANativeWindow继承）。SurfaceTexture相反，我们可以理解为帧数据的一个消费者。

SurfaceTexture中有一个单词Texture(材质，也叫纹理)。什么是材质？可能做过游戏开发的就有概念。之前没做过游戏，只是听说过，要说清楚什么是材质，不知该怎么说。我们先从代码看起。

Android里可以通过OpenGL接口创建一个材质，返回就是材质ID。         
```java
        int[] textureHandles = new int[1];
        int textureHandle;

        //CTX有一个材质管理器，材质ID就是生成一个唯一ID
        //http://androidxref.com/5.0.0_r2/xref/frameworks/native/opengl/libagl/texture.cpp#891
        GLES20.glGenTextures(1, textureHandles, 0);
        textureHandle = textureHandles[0];
        GlUtil.checkGlError("glGenTextures");
```
接着，我们要绑定材质。
```java
        //http://androidxref.com/5.0.0_r2/xref/frameworks/native/opengl/libagl/texture.cpp#865
        //http://androidxref.com/5.0.0_r2/xref/frameworks/native/opengl/libagl/TextureObjectManager.cpp#252
        // Bind the texture handle to the 2D texture target.
        // 通过ID, new EGLTextureObject, 并保存, 同时设为当前active材质
        GLES20.glBindTexture(GLES20.GL_TEXTURE_2D, textureHandle);
```

设置材质的一些属性，这个不太懂，可以先不理。
```java
        // Configure min/mag filtering, i.e. what scaling method do we use if what we're rendering
        // is smaller or larger than the source image.
        GLES20.glTexParameteri(GLES20.GL_TEXTURE_2D, GLES20.GL_TEXTURE_MIN_FILTER, GLES20.GL_LINEAR);
        GLES20.glTexParameteri(GLES20.GL_TEXTURE_2D, GLES20.GL_TEXTURE_MAG_FILTER, GLES20.GL_LINEAR);
        GlUtil.checkGlError("loadImageTexture");
```

最后，将位图关联到材质。
```java
        //会自动关联到上面Bind的材质（就是当前的活动材质），材质会对应一个EGLTextureObject对象, 这个对象通过GGLSurface会分配空间。
        //这里是把bitmap的像素点，复制到了材质的缓存。材质可能理解为OpenGL环境的中一幅位图。
        // Load the data from bitmap into the texture handle.
        GLUtils.texImage2D(GLES20.GL_TEXTURE_2D, 0, bmp, 0);
        GlUtil.checkGlError("loadImageTexture");
```
重点来了，textImage2D会调用
```c
native private static int native_texImage2D(int target, int level, int internalformat,
          Bitmap bitmap, int type, int border)方法, 参数为：
target = GLES20.GL_TEXTURE_2D        
level = 0        
internalformat = -1      
bitmap = 传入的bitmap       
type = -1        
border = 0      
```
native_texImage2D的的实现函数是
```c
static jint util_texImage2D(JNIEnv *env, jclass clazz,
        jint target, jint level, jint internalformat,
        jobject jbitmap, jint type, jint border)
{
    SkBitmap const * nativeBitmap =
            (SkBitmap const *)env->GetLongField(jbitmap, nativeBitmapID);
    const SkBitmap& bitmap(*nativeBitmap);
    SkColorType colorType = bitmap.colorType();
    if (internalformat < 0) {
        internalformat = getInternalFormat(colorType);
    }
    if (type < 0) {
        type = getType(colorType);
    }
    int err = checkFormat(colorType, internalformat, type);
    if (err)
        return err;
    bitmap.lockPixels();
    const int w = bitmap.width();
    const int h = bitmap.height();
    const void* p = bitmap.getPixels();
    if (internalformat == GL_PALETTE8_RGBA8_OES) {
        if (sizeof(SkPMColor) != sizeof(uint32_t)) {
            err = -1;
            goto error;
        }
        const size_t size = bitmap.getSize();
        const size_t palette_size = 256*sizeof(SkPMColor);
        const size_t imageSize = size + palette_size;
        void* const data = malloc(imageSize);
        if (data) {
            void* const pixels = (char*)data + palette_size;
            SkColorTable* ctable = bitmap.getColorTable();
            memcpy(data, ctable->lockColors(), ctable->count() * sizeof(SkPMColor));
            memcpy(pixels, p, size);
            ctable->unlockColors();
            glCompressedTexImage2D(target, level, internalformat, w, h, border, imageSize, data);
            free(data);
        } else {
            err = -1;
        }
    } else {
        glTexImage2D(target, level, internalformat, w, h, border, internalformat, type, p);
    }
error:
    bitmap.unlockPixels();
    return err;
}
```
internalformat及type小于0时，值根据当前bitmap进行获取，并获取了bitmap的宽高及像素指针，接着根据internalformat值，有两个分支；internalformat的值不为GL_PALETTE8_RGBA8_OES（一种压缩的格式）时，会调用glTexImage2D。
```c
void glTexImage2D(
        GLenum target, GLint level, GLint internalformat,
        GLsizei width, GLsizei height, GLint border,
        GLenum format, GLenum type, const GLvoid *pixels)
{
    ogles_context_t* c = ogles_context_t::get();
    if (target != GL_TEXTURE_2D) {
        ogles_error(c, GL_INVALID_ENUM);
        return;
    }
    if (width<0 || height<0 || border!=0 || level < 0) {
        ogles_error(c, GL_INVALID_VALUE);
        return;
    }
    if (format != (GLenum)internalformat) {
        ogles_error(c, GL_INVALID_OPERATION);
        return;
    }
    if (validFormatType(c, format, type)) {
        return;
    }

    int32_t size = 0;
    GGLSurface* surface = 0;
    int error = createTextureSurface(c, &surface, &size,
            level, format, type, width, height);
    if (error) {
        ogles_error(c, error);
        return;
    }

    if (pixels) {
        const int32_t formatIdx = convertGLPixelFormat(format, type);
        const GGLFormat& pixelFormat(c->rasterizer.formats[formatIdx]);
        const int32_t align = c->textures.unpackAlignment-1;
        const int32_t bpr = ((width * pixelFormat.size) + align) & ~align;
        const size_t size = bpr * height;
        const int32_t stride = bpr / pixelFormat.size;

        GGLSurface userSurface;
        userSurface.version = sizeof(userSurface);
        userSurface.width  = width;
        userSurface.height = height;
        userSurface.stride = stride;
        userSurface.format = formatIdx;
        userSurface.compressedFormat = 0;
        userSurface.data = (GLubyte*)pixels;

        int err = copyPixels(c, *surface, 0, 0, userSurface, 0, 0, width, height);
        if (err) {
            ogles_error(c, err);
            return;
        }
        generateMipmap(c, level);
    }
}
```
大致看代码，做了三步操作，第一步是调用createTextureSurface创建了GGLSurface（surface），第二步用bitmap的宽、高、像素指针信息临时构造了一个GGLSurface（userSurface），第三步将userSurface中的像素点复制到surface。
```c
int createTextureSurface(ogles_context_t* c,
        GGLSurface** outSurface, int32_t* outSize, GLint level,
        GLenum format, GLenum type, GLsizei width, GLsizei height,
        GLenum compressedFormat = 0)
{
    // find out which texture is bound to the current unit
    const int active = c->textures.active;
    const GLuint name = c->textures.tmu[active].name;

    // convert the pixelformat to one we can handle
    const int32_t formatIdx = convertGLPixelFormat(format, type);
    if (formatIdx == 0) { // we don't know what to do with this
        return GL_INVALID_OPERATION;
    }

    // figure out the size we need as well as the stride
    const GGLFormat& pixelFormat(c->rasterizer.formats[formatIdx]);
    const int32_t align = c->textures.unpackAlignment-1;
    const int32_t bpr = ((width * pixelFormat.size) + align) & ~align;
    const size_t size = bpr * height;
    const int32_t stride = bpr / pixelFormat.size;

    if (level > 0) {
        const int active = c->textures.active;
        EGLTextureObject* tex = c->textures.tmu[active].texture;
        status_t err = tex->reallocate(level,
                width, height, stride, formatIdx, compressedFormat, bpr);
        if (err != NO_ERROR)
            return GL_OUT_OF_MEMORY;
        GGLSurface& surface = tex->editMip(level);
        *outSurface = &surface;
        *outSize = size;
        return 0;
    }

    sp<EGLTextureObject> tex = getAndBindActiveTextureObject(c);
    status_t err = tex->reallocate(level,
            width, height, stride, formatIdx, compressedFormat, bpr);
    if (err != NO_ERROR)
        return GL_OUT_OF_MEMORY;

    tex->internalformat = format;
    *outSurface = &tex->surface;
    *outSize = size;
    return 0;
}
```
