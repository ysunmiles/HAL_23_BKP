# HAL_23_BKP

## 简介

本项目基于 STM32F103 系列 MCU 和 STM32 HAL 库，演示了 RTC 备份寄存器（Backup Data Register）的读写操作。
项目通过 OLED 屏幕实时显示 RTC 备份寄存器 DR1 的数值，并提供按钮中断写入功能，使用 STM32CubeMX 生成的 CMake 构建配置。

## 主要功能

- 初始化并使用 STM32 HAL 驱动 STM32F103 MCU
- 配置 RTC 和备份寄存器，实现数据长期保存功能
- 通过软件 I2C 方式驱动 OLED 显示屏（PB8=SCL，PB9=SDA）
- 实时读取和显示 RTC_BKP_DR1 中的数值（16进制格式显示）
- 外部按钮中断触发，将指定值（0x0312）写入 RTC 备份寄存器
- 演示 RTC 备份寄存器在系统复位、掉电情况下的数据保留特性
- OLED 清屏、显示字符、显示字符串、显示多种数值格式等功能

## 关键文件

- `CMakeLists.txt`：项目根 CMake 构建脚本
- `CMakePresets.json`：配置和构建预设，支持 `Debug` 和 `Release`
- `config.ioc`：STM32CubeMX 项目配置
- `Core/Src/main.c`：主程序入口
- `Core/Src/OLED.c`：OLED 控制逻辑与软件 I2C 实现
- `Core/Inc/OLED.h`：OLED 功能接口声明
- `Core/Inc/OLED_Font.h`：OLED 字库数据
- `cmake/user_sources.cmake`：自定义源文件和 include 路径注册
- `Drivers/`：STM32 HAL 库源文件和 CMSIS 头文件

## 构建环境与依赖

- CMake 3.22 及以上
- Ninja 构建器
- ARM GCC 交叉编译器（如 `arm-none-eabi-gcc`）
- STM32 HAL 库（包含在 `Drivers/` 目录中）

## 构建步骤

推荐使用 VS Code 的 CMake 工具或命令行：

```bash
cd d:/Electronics/HAL_Projects/HAL_23_BKP
cmake --preset Debug
cmake --build --preset Debug
```

## 运行与下载

1. 生成固件之后，使用 ST-Link 或其他支持的下载工具烧录生成的 ELF/HEX/BIN 文件到目标板。
2. 重新上电后，OLED 屏幕应显示主程序中指定的字符串。

## 硬件说明

- 目标 MCU：STM32F103 系列
- OLED 使用软件 I2C 模拟，默认引脚：
  - `PB8`：I2C SCL
  - `PB9`：I2C SDA
- RTC 时钟源：LSI（内部低速时钟，32.768 kHz）
- 外部按钮：`PA8`（用于触发中断，写入备份寄存器）

## 工作原理

1. **RTC 初始化**：配置 RTC 和备份寄存器
2. **主循环**：
   - 每 500ms 读取一次 RTC_BKP_DR1 寄存器值
   - 以 16 进制格式在 OLED 屏幕显示该值
3. **按钮中断**：
   - 按下按钮时触发外部中断
   - 在中断服务程序中写入值 0x0312 到 RTC_BKP_DR1
4. **掉电保护**：数据存储在 RTC 备份寄存器中，系统复位或掉电后数据仍保留

## 许可

MIT License
