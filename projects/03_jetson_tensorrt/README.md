# Project 03 - Jetson C++ TensorRT Detection

## Goal

在 NVIDIA Jetson 上构建 C++ TensorRT 检测程序，贯通模型、图像预处理、推理、后处理和性能测量。

## Skills

- Jetson Linux 与 C++
- OpenCV 图像 / 视频处理
- ONNX 与 TensorRT
- CUDA buffer、异步执行与端侧 profiling

## Planned Architecture

计划拆分输入、预处理、TensorRT engine、推理上下文、后处理、显示 / 输出和性能统计模块。

## Milestones

- [ ] 验证 Jetson 软件与硬件环境。
- [ ] 使用 TensorRT 运行最小模型。
- [ ] 接入 OpenCV 图片或视频输入。
- [ ] 完成检测前后处理与正确性验证。
- [ ] 测量延迟、吞吐、内存、功耗和温度。

