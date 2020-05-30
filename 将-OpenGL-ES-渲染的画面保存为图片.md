核心函数是 `glReadPixels`, 必须在 GLThread 线程中才能有效工作。

具体代码如下：

```kotlin
val w = mSurfaceSize.x.toInt() * 2
val h = mSurfaceSize.y.toInt() * 2
val screenshotSize = w * h
val pixels = IntBuffer.allocate(screenshotSize)
GLES20.glReadPixels(0, 0, w, h, GLES20.GL_RGBA, GLES20.GL_UNSIGNED_BYTE, pixels)
GlobalScope.launch {
    val buffer = IntBuffer.allocate(screenshotSize)
    for (i in 0 until h) {
        for (j in 0 until w) {
            buffer.put((h - i - 1) * w + j, pixels.get(i * w + j));
        }
    }
    val config = Bitmap.Config.ARGB_8888
    val bitmap = Bitmap.createBitmap(w, h, config)
    bitmap.eraseColor(Color.argb(0, 255, 255, 255))
    bitmap.copyPixelsFromBuffer(buffer)
    val out = FileOutputStream(savePath)
    bitmap.compress(Bitmap.CompressFormat.JPEG, 100, out)
}
```

代码参考了 [Android OpenGL save black image](https://stackoverflow.com/questions/39936762/android-opengl-save-black-image) 和 [Save bitmap to location](https://stackoverflow.com/questions/649154/save-bitmap-to-location) 两个 sof 的提问回答，另有一个提问回答也可用：[Capture rendered image from OpenGL in Android and save it to a JPEG](https://stackoverflow.com/questions/18400306/capture-rendered-image-from-opengl-in-android-and-save-it-to-a-jpeg).

这里没有仔细研究代码，等后续补充吧。。。可能吧。