# Devicetree HOWTOs
本页面提供了使用设备树完成任务的分步建议。
> 请参阅故障排除设备树以获取故障[排除建议](https://docs.zephyrproject.org/latest/build/dts/troubleshooting.html#dt-trouble)。

## 获取您的设备树和生成的头文件

- 主板的设备树 (BOARD.dts) 通过 #include 预处理器指令引入常用节点定义。这至少包含 SoC 的 .dtsi 文件。查看设备树内容的一种方法是打开这些文件，例如，查看 dts/<ARCH>/<vendor>/<soc>.dtsi，但这可能很耗时。
- 如果您只想查看主板的“最终”设备树，请构建一个应用程序并打开构建目录中的 zephyr.dts 文件。