---
title: 网表（Netlist）
date: 2026-12-21 00:31:00
categories: ic
tags:
  - ic
  - eda
  - netlist
---

## 1. 什么是网表（Netlist）？

**网表（Netlist）** 是英文 **Net（线网）** 和 **List（列表）** 的组合词，直译为“线网列表”。它是集成电路（IC）和印刷电路板（PCB）设计中最核心的数据文件之一，本质上是一张**纯文本的电路连接关系清单**。

在设计流程中，网表充当了**“桥梁”**的角色：它把工程师编写的抽象逻辑代码（或手工绘制的原理图），翻译成后续仿真工具、时序分析工具以及后端物理版图工具能够直接读取的标准化连接数据。

### 核心术语拆解
要把网表看懂，必须分清以下四个基本概念：

* **Net（线网 / `wire`）**：指电学上直接导通、电位相等的同一组导线。无论一根信号线（如时钟 `CLK`）分出多少个分支、连接多少个端点，只要物理上连在一起，在网表中都算作同一个 **Net**。
* **Cell / Device（标准单元 / 器件）**：挂在“网”上干活的功能模块，例如数字电路中的与门（`AND2`）、触发器（`DFF`），或模拟电路中的晶体管（`MOS`）、电阻（`R`）、电容（`C`）。**注意：器件不是 Net。**
* **Instance（实例）**：电路中每一个具体器件的唯一编号（例如 `U1`、`U2`、`R1`），用于区分同一类型的不同器件。
* **Pin / Port（引脚 / 端口）**：器件或模块伸出来的接线端点，用于将 **Net** 连接到 **Instance** 上。

---

## 2. 网表在芯片完整设计流程中的流转

从一行行高级代码到最终送往晶圆厂的物理版图，网表贯穿了数字芯片设计（RTL-to-GDSII）的全生命周期，并在不同阶段演变为不同形态：

```mermaid
flowchart TD
    RTL["<b>1. RTL 设计阶段</b><br/>工程师编写行为级 Verilog/SystemVerilog 代码<br/>(描述功能逻辑，不涉及具体硬件)"]
    
    SYN["<b>2. 逻辑综合 (Synthesis)</b><br/>工具：Design Compiler / Genus<br/>结合工艺库 (.lib) 将逻辑翻译为标准单元"]
    
    SYN_NET["<b>综合后网表 (Post-Syn Netlist)</b><br/>纯结构级 .v 文件：仅有标准单元例化与 wire 连接"]
    
    LEC1["<b>形式验证 (LEC / Formality)</b><br/>数学比对：证明 [综合后网表] == [RTL 源码]"]
    
    PNR["<b>3. 布局布线 (Place & Route)</b><br/>工具：Innovus / ICC2<br/>摆放单元位置、插入时钟树(CTS)与缓冲器(Buffer)、连金属线"]
    
    PNR_NET["<b>后端物理网表 (Post-P&R / PG Netlist)</b><br/>新增了缓冲器/时钟树单元，并显式连接了电源地 (VDD/VSS)"]
    
    GDS["<b>4. 物理版图 (GDSII)</b><br/>芯片最终的几何图形与金属走线数据"]
    
    EXT_NET["<b>版图提取网表 (Extracted SPICE/CDL Netlist)</b><br/>工具：Calibre / StarRC 从版图几何图形反向还原的晶体管网表"]
    
    LVS["<b>5. 版图与原理图一致性检查 (LVS)</b><br/>终极核对：比对 [后端物理网表] == [版图提取网表]<br/>确保画出来的物理版图与逻辑连接 100% 一致"]

    RTL --> SYN
    SYN --> SYN_NET
    RTL -.->|作为黄金标准| LEC1
    SYN_NET -.->|逻辑等价性检查| LEC1
    SYN_NET --> PNR
    PNR --> PNR_NET
    PNR --> GDS
    GDS --> EXT_NET
    PNR_NET -.->|作为黄金标准| LVS
    EXT_NET -.->|物理连接一致性比对| LVS

    style SYN_NET fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style PNR_NET fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style EXT_NET fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
```

### 各阶段网表的核心演变
1. **综合后网表（Post-Synthesis Netlist）**：首次生成的门级网表。此时电路只有逻辑门和连线，还没有物理位置概念，通常不包含电源/地（VDD/VSS）引脚连接。
2. **后端网表（Post-P&R Netlist）**：经过布局布线后，后端工具为了修补时序（Setup/Hold）和驱动能力，会在网表里**插入大量缓冲器（Buffer/Inverter）**，并构建时钟树（CTS）。流片前还会输出包含电源和地连接的 **PG Netlist（Power/Ground Netlist）**。
3. **版图提取网表（Extracted Netlist）**：当芯片的物理版图（GDSII）画好后，验证工具（如 Calibre）会扫描版图上的多晶硅和金属层，反向“翻译”出一份晶体管级的 SPICE/CDL 网表，用来做 **LVS（Layout Versus Schematic）** 比对，确保施工图纸（版图）没有连错线或漏掉器件。

---

## 3. 网表长什么样？（代码示例）

虽然概念上是一张“连接清单”，但在实际工程中，网表会根据领域不同采用不同的语言格式。

### 3.1 数字门级网表（Gate-level Verilog Netlist）
数字芯片设计通常直接使用 `.v`（或 `.vg`）作为网表后缀。它属于 Verilog 语言的极简子集（结构级描述），**不包含任何 `always`、`if-else` 或运算符**，通篇只有线网声明和器件例化。

**【综合前的 RTL 源码 (`mux2to1.v`)】**
```verilog
module mux2to1 (
    input  wire a, b, sel,
    output wire y
);
    // 行为级逻辑描述
    assign y = sel ? b : a;
endmodule
```

**【综合后的门级网表 (`mux2to1_netlist.v`)】**
```verilog
module mux2to1 ( a, b, sel, y );
  input a, b, sel;
  output y;
  
  // 1. 线网声明（纯粹的 Net）
  wire n1, n2, n3;

  // 2. 器件例化（挂在 Net 上的具体工艺库单元）
  INV_X1  U1 ( .A(sel), .ZN(n1) );              // 反相器 U1
  AND2_X1 U2 ( .A1(a),  .A2(n1),  .ZN(n2) );    // 与门 U2
  AND2_X1 U3 ( .A1(b),  .A2(sel), .ZN(n3) );    // 与门 U3
  OR2_X1  U4 ( .A1(n2), .A2(n3),  .ZN(y) );     // 或门 U4
endmodule
```

### 3.2 模拟晶体管级网表（SPICE Netlist）
模拟IC设计（以及数字后端做 LVS 时）通常使用 `.sp`、`.spi` 或 `.cdl` 后缀，直接按行列出晶体管和无源器件的连接关系：

```spice
* 器件实例名   漏极Net   栅极Net   源极Net   衬底Net   器件模型及尺寸
M1            OUT       IN        VDD       VDD       PMOS W=2u L=0.18u
M2            OUT       IN        GND       GND       NMOS W=1u L=0.18u
C1            OUT       GND       10fF
```

---

## 4. 网表的核心本质

1. **只描述“连接”，不描述“内部功能”**
   网表只记录“用到了哪些积木（Instance）”以及“积木之间怎么插接（Net）”。至于 `AND2_X1` 内部由几个晶体管组成、延迟是多少纳秒，全部剥离存放在晶圆厂提供的**工艺库（Standard Cell Library / PDK）**中。
2. **逻辑关系隐含在拓扑结构中**
   网表虽然没有逻辑判断语句，但只要结合工艺库中每个单元的真值表，顺着连线推演，其布尔逻辑与综合前的 RTL 代码完全等价。
3. **不包含物理延迟参数（通常分离存储）**
   导线长度、寄生电容/电阻、信号传输延迟等物理信息，通常存放在 `.spef`（寄生参数文件）或 `.sdf`（标准延迟文件）中，在静态时序分析（STA）和后仿真时与网表配合加载。

---

## 5. 工程实战：如何检索百万行级网表？

现代大型 SoC 芯片的网表动辄数百万甚至上千万行（常以 `.v.gz` 压缩存储），工程师通常分三个层级进行检索与分析：

| 工具类别 | 代表工具 / 命令 | 适用场景与优势 |
| :--- | :--- | :--- |
| **图形化调试工具** | **Verdi**、SimVision、Visualizer | **排查逻辑 Bug**：在后台将纯文本网表实时还原为可交互的原理图（Schematic），支持一键追踪信号前后级（Trace）并叠加波形数值。 |
| **EDA 内置 Tcl 命令** | `get_nets`、`get_pins`、`all_fanin`、`all_fanout`、`report_net` | **时序与物理分析**：在 DC、PrimeTime、Innovus 中毫秒级查询某根线的扇出数量、驱动源及完整路径。 |
| **轻量级命令行/脚本** | `zgrep`、`ripgrep`、`awk`、Python (`PyVerilog`) | **快速定位与批量统计**：无需启动大型 EDA 软件，直接在终端跨压缩包搜索行号，或用脚本将网表解析为图（Graph）做定制化规则检查。 |
