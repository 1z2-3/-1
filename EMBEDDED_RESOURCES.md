# 嵌入式学习资源清单

以下是为你整理的书籍与视频/课程资源，便于直接在仓库中查阅与跟进学习。包括书籍、在线视频与课程推荐，以及简单说明和建议用途。

## 一、推荐书籍（按由浅入深）

- 《Making Embedded Systems》 — Elecia White
  - 适合入门，讲工程思路、常见模式与实践技巧，容易读且实用。

- 《Embedded Systems: Introduction to Arm Cortex‑M Microcontrollers》（Valvano 系列）
  - 面向 ARM Cortex‑M，讲寄存器级、外设、定时、串口、ADC、DMA 等基础，适合 STM32 类 MCU 学习。

- 《The Definitive Guide to ARM Cortex‑M3/M4》 — Joseph Yiu
  - 深入 ARM Cortex‑M 架构、中断、异常与性能优化，适合掌握底层细节的学习者。

- 《Programming Embedded Systems in C and C++》 — Michael Barr & Anthony Massa
  - 强调嵌入式 C 编程实践、内存与调试技巧。

- 《Real‑Time Concepts for Embedded Systems》 — Qing Li & Caroline Yao
  - 实时系统与 RTOS 原理（��务调度、同步、优先级反转、延迟分析）。

- 《Linux Device Drivers（第三版）》 — Jonathan Corbet 等
  - 如果目标是嵌入式 Linux / 驱动开发，这本是权威。

- FreeRTOS 官方文档与示例（在线）
  - 实操 RTOS 最好的方式就是看官方示例并在开发板上跑。


## 二、视频与在线课程

- Shape the World: Microcontroller Input/Output（Valvano 教授课程）
  - 配套教材与大量实验，适合 Cortex‑M 入门。

- Coursera / edX / Udemy 上的 Embedded Systems、Microcontroller、RTOS 课程
  - 可按评分与内容选择。

- YouTube 频道（推荐）：
  - Ben Eater（计算机底层与硬件基础）
  - GreatScott! / Adafruit（电子与外设项目）
  - Andreas Spiess（ESP32 / IoT）

- Bilibili（中文视频）
  - 搜索“STM32 教程”、“FreeRTOS 教程”、“嵌入式 入门”可找到系统化系列；优先选择带演示和源码的课程。


## 三、使用建议

- 每学一项理论，务必上板子做 Demo（GPIO、UART、I2C、SPI、ADC、DMA、RTOS 任务等）。
- 把自己的项目代码与说明放到仓库的 `projects/` 目录，写好 README，形成作品集。
- 推荐在仓库内按主题建立目录：
  - books/  （书籍笔记或摘录）
  - videos/ （课程与视频链接、笔记）
  - projects/（实验代码与说明）


## 四、下一步自动化（可选）
我可以帮你把这些资源拆成多个文件并放到仓库里，例如：
- books/README.md（每本书的笔记与链接）
- videos/README.md（视频/课程逐条链接与笔记）
- learning_plan.md（学习计划与每周任务）

要我继续分文件存入仓库吗？如果要，请确认目录结构或告诉我你希望的文件名。
