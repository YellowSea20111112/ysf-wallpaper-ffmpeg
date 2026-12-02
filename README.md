# ysf-wallpaper-ffmpeg

YSF Wallpaper 场景转 MP4 管线使用的 LGPL FFmpeg n7.1 对应源码与构建配置。

这个仓库只解决一件事：把 apolline 渲染出来的 **rawvideo 裸帧**编码成 **H.264**，再封装成 **MP4**。它不包含 YSF Wallpaper 主程序源码，也不包含壁纸场景资源。

## 对应二进制

- 文件名：`ffmpeg-mp4.exe`
- 下载：<https://github.com/YellowSea20111112/ysf-wallpaper-ffmpeg/releases/tag/26.12.02>
- 版本：FFmpeg n7.1
- 体积：1,549,824 字节（约 1.48 MiB）
- 许可：LGPL v2.1 或更高版本（不是 GPL）
- 形态：静态单文件，不需要额外 FFmpeg DLL

## 能力范围

只保留这一条链路：

```text
rawvideo 裸帧（RGBA / YUV 等）
→ scale/format 自动转换
→ h264_mf（Windows Media Foundation H.264 编码）
→ MP4 封装
```

保留的组件：

- 编码器：`h264_mf`
- 封装器：`mp4`、`mov`
- 输入：`rawvideo` 解复用器与解码器
- 协议：`file`、`pipe`
- 滤镜：`scale`、`format` 及其依赖带出的少量基础滤镜
- 硬件加速：Media Foundation

没有的组件：

- `libx264`、`libx265`、`libopenh264`
- 音频编码与音频封装
- 视频解码器（除 `rawvideo`）
- 网络协议
- `ffprobe`、`ffplay`
- 字幕和大部分滤镜
- 任何 GPL 组件

## 构建方式

源码：FFmpeg n7.1  
源码包：`ffmpeg-n7.1.tar.gz`  
SHA-256：`7DDAD2D992BD250A6C56053C26029F7E728BEBF0F37F80CF3F8A0E6EC706431A`

编译器：w64devkit 2.11.0（GCC 16.2.0）  
构建环境：Windows x64，w64devkit 的 `sh`

```sh
tar -xzf ffmpeg-n7.1.tar.gz
cd FFmpeg-n7.1

./configure \
  --target-os=mingw32 \
  --arch=x86_64 \
  --disable-everything \
  --enable-encoder=h264_mf \
  --enable-muxer=mp4 \
  --enable-demuxer=rawvideo \
  --enable-decoder=rawvideo \
  --enable-protocol=file,pipe \
  --enable-filter=scale,format \
  --enable-mediafoundation \
  --enable-static \
  --disable-shared \
  --enable-small \
  --disable-autodetect \
  --disable-x86asm \
  --disable-network \
  --disable-ffprobe \
  --disable-ffplay \
  --disable-doc \
  --disable-debug

make -j
```

构建产物 `ffmpeg.exe` 重命名为 `ffmpeg-mp4.exe`。

## 许可

本仓库是 FFmpeg n7.1 的对应源码，未修改 FFmpeg 源码，只使用上面的 configure 参数裁剪组件。

FFmpeg 以 LGPL v2.1 或更高版本授权。分发 `ffmpeg-mp4.exe` 时请保留 `LICENSE`，并让接收者能够获得本仓库中的对应源码与构建配置。

`ffmpeg-mp4.exe` 由闭源主程序以独立进程方式调用，不静态链接进主程序。
