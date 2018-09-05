h1=. 等离子小孔切割系统通信框架设计

h2. 一、 总述

* 现在我们需要实现等离子切割系统中不同设备组件之间的通信。这些设备包括：切割数控系统（CNC）、等离子电源（PowerSource）、气体箱（GasControl）、调高器（HC）、扩展设备（ATChanger、Colling）等。
* 通信方式有：串口（RS232或者RS485），以太网口。无论采用何种通信方式，都要遵循特定厂家的通信协议标准。
* 凯尔贝等离子电源产品各个组件之间的通信通过串口（RS232或者RS485）来实现的，并遵循凯尔贝的标准。

h2. 二、 配套凯尔贝等离子电源系统的通信特性分析

* 串口传输按字节: 数据位 8 bit / 偶校验 /停止位 1 bit / 波特率9600 Baud.
* 按照主从原理实现通信。一般来说，CNC主机是主，凯尔贝设备（Power Source、Gas Control）是从。
* 通信的案例:
** CNC主机 -》气体箱
** CNC主机 -》等离子电源
** CNC主机 -》气体箱、等离子电源
** CNC主机 -》扩展设备
** 气体箱 -》等离子电源（特殊案例）
* 通信要素：请求question（主）、命令Command（主）、应答answer（从）。
* Protocol frame、Protocol number、CRC value

h2. 三、主系统通信框架设计

* 应用层API接口
** 等离子电源
<pre>
// 获取参数 实际切割电流 1 = 1 A
UInt16 GetActualValueCuttingCurrent();
// 获取参数 实际切割电压 1 = 1 V
UInt16 GetActualValueCuttingVoltage();
// 获取参数 切割电流参考值 1 = 1 A
UInt16 GetReferenceValueCuttingCurrent();
// 获取参数 拐角电流参考值 1 = 1 A
UInt16 GetReferenceValueCornerCurrent();
// 获取参数 1 = 100 ms (If PowerModul HiFocus 600i then 0)
UByte GetTimePreFlowGas();
// 获取参数 1 = 100 ms (If PowerModul HiFocus 600i then 0)    
UByte GetTimePostFlowGas();
// 获取参数 上升沿时间 1 = 10 ms
UByte GetTimeOfUpSlope();
// 获取参数 下降沿时间1 = 10 ms
UByte GetTimeOfDownSlope();
// 获取参数 状态代码
UByte GetStatusCode();
// 获取参数 错误代码
UInt16 GetLastErrorCode();
// 获取参数 切割时间 1 = 1 s
UInt16 GetTimeOfCuts();
// 获取参数 切割数目
UInt16 GetNumberOfCuts();
// 获取参数 断弧次数
UInt16 GetNumberOfArcInterruptions();
// 获取参数 数字输入1
UByte GetDigitalInputs1();
// 获取参数 数字输入2
UByte GetDigitalInputs2();
// 获取参数 报警代码 (HiFocus 280i, 360i, 440i otherwise 0)
UByte GetWarningCode();
// 获取参数 数字信号 (HiFocus 280i, 360i, 440i from Version 3.00 otherwise 0)
UByte GetDigitalSignals();

// 设置切割电流参考值
bool SetReferenceValueOfCuttingCurrent(UInt16);
// 设置拐角电流lowering百分比
bool SetLoweringOfCornerCurrent(UByte);
// 设置预气流时间
bool SetTimeOfPreFlowGas(UByte);
// 设置后气流时间
bool SetTimeOfPostFlowGas(UByte);
// 设置上升沿时间
bool SetTimeOfUpSlope(UByte);
// 设置下降沿时间
bool SetTimeOfDownSlope(UByte);
// 设置数字信号：
bool SetDigitalSignals(UByte);
//    工艺等级technology range
//    CNC的工艺等级
//    气体测试gas test
//    拐角信号corner

// 获取数字输入1
//     arc Current  ：cutting current flowing
//     main arc     ：current relay for main arc has switched（1 -> yes）
//     transfer arc ：current relay for transfer arc has switched（1 -> yes）
//     pilot arc    ：current relay for pilot arc has switched（1 -> yes）
//     喷嘴距离是否小于最小值 （1 -> yes）
//     信号Torch_On是否有效 (from CNC or manual torch) （1 -> yes）
//     信号RC_Torch_Off是否有效（1 -> yes）
//     信号RC_Torch_On是否有效（1 -> yes）
//     module 1   ：current relay for module 1 has switched （1 -> yes）
//     module 2   ：current relay for module 2 has switched （1 -> yes）
//     信号POWERMODUL_On是否有效（1 -> yes）
//     UWP模式是否被激活（1 -> yes）

// 获取数字输入2
//     喷嘴距离是否正在被监控 （0 -> yes）
//     是否选择二级气体模式   （1 -> yes）
//     气体测试开关是否已经被操作（1 -> yes）
//     被选择的工艺等级 (0 -> range 1；1-> range 2 or range 3）
//     拐角信号是否有效 （1 -> yes）
//     遥控模式RC mode是否启用（1 -> yes）
//     CNC模式：CNC的数值是否被顺序接收（1 -> yes）
//     压强测试是否启用（1 -> yes）
//     被选择的割枪 （0 -> PerCut 370.1；1 -> PerCut 370.2/PerCut 450)
//     被选择的气体模式 (0 -> single gas mode ；1 -> mix gas mode)
//     是否做气体转换（1 -> yes）
//     启动气体start gas（1 -> yes）
</pre>
** 气体箱
<pre>
// 获取参数 气体代码
UInt16 GetGasCodeHex();
// 获取参数 PG1气体百分比的参考值 1 = 1 scale value
UInt16 GetReferenceValueOfScaleValuesPG1();
// 获取参数 PG2气体百分比的参考值 1 = 1 scale value
UInt16 GetReferenceValueOfScaleValuesPG2();
// 获取参数 PG3气体百分比的参考值 1 = 1 scale value
UInt16 GetReferenceValueOfScaleValuesPG3();
// 获取参数 WG1气体百分比的参考值 1 = 1 scale value
UInt16 GetReferenceValueOfScaleValuesWG1();
// 获取参数 WG2气体百分比的参考值 1 = 1 scale value
UInt16 GetReferenceValueOfScaleValuesWG2();
// 获取参数 PG2气体压强的参考值 1 = 0.1 bar
UInt16 GetReferenceValueOfPressurePG2();
// 获取参数 PG3气体压强的参考值 1 = 0.1 bar
UInt16 GetReferenceValueOfPressurePG3();
// 获取参数 WG1气体压强的参考值 1 = 0.1 bar
UInt16 GetReferenceValueOfPressureWG1();
// 获取参数 WG2气体压强的参考值 1 = 0.1 bar
UInt16 GetReferenceValueOfPressureWG2();
// 获取参数 特定代码
UInt16 GetSpecialCodeHex(); 
// 获取参数 切割电流的参考值 1 = 1 A
UInt16 GetReferenceValueOfCuttingCurrent();
// 获取参数 切割压强的参考值 1 = 0.1 bar
UInt16 GetReferenceValueOfCuttingPressure();
// 获取参数 状态代码
UInt16 GetStatusCode();
// 获取参数 错误代码
UInt16 GetErrorCode();

// 设置参数 气体代码
bool SetGasCodeHex(UInt16);
// 设置参数 PG1气体百分比的参考值
bool SetReferenceValueOfScaleValuesPG1(UInt16);
// 设置参数 PG2气体百分比的参考值 1 = 1 scale value
bool SetReferenceValueOfScaleValuesPG2(UInt16);
// 设置参数 PG3气体百分比的参考值 1 = 1 scale value
bool SetReferenceValueOfScaleValuesPG3(UInt16);
// 设置参数 WG1气体百分比的参考值 1 = 1 scale value
bool SetReferenceValueOfScaleValuesWG1(UInt16);
// 设置参数 WG2气体百分比的参考值 1 = 1 scale value
bool SetReferenceValueOfScaleValuesWG2(UInt16);
// 设置参数 PG2气体压强的参考值 1 = 0.1 bar
bool SetReferenceValueOfPressurePG2(UInt16);
// 设置参数 PG3气体压强的参考值 1 = 0.1 bar
bool SetReferenceValueOfPressurePG3(UInt16);
// 设置参数 WG1气体压强的参考值 1 = 0.1 bar
bool SetReferenceValueOfPressureWG1(UInt16);
// 设置参数 WG2气体压强的参考值 1 = 0.1 bar
bool SetReferenceValueOfPressureWG2(UInt16);
// 设置参数 特定代码
bool SetSpecialCodeHex(UInt16); 
// 设置参数 切割电流参考值 1 = 1 A
bool SetReferenceValueOfCuttingCurrent(UInt16);
// 设置参数 切割压强参考值 1 = 0.1 bar
bool SetReferenceValueOfCuttingPressure(UInt16);
</pre>

* 通信端口类 ComminicationPort： 
** Serial Port
** Network Port

<pre>
打开通信端口 bool Open();
关闭通信端口 bool Close();
读信息 bool Read(unsigned char *buffer, unsigned short start_addr，unsigned int size);
写信息 bool Write(unsigned char *buffer, unsigned short start_addr, unsigned int size);
</pre>

* 等离子电源类PlasmaPowerSource （驱动层API）

<pre>
// 请求获取等离子电源的设备信息：设备类型、版本信息
bool Query_Device_Information(Device &);

// 请求获取等离子电源的参数
bool Query_PS_Parameter(PS_Parameter &);

// 发命令，设置远端模式，发送参数（long）
bool Command_Extern_PS_Long();

// 发命令，设置远端模式，发送参数（long）
bool Command_Extern_PS_Short();

// 发命令，关闭远端模式
bool Command_Remote_Mode_Off();
</pre>

* 气体箱类GasController （驱动层API）

<pre>
// 请求获取等离子气体箱的设备信息：设备类型、版本信息
bool Query_Device_Information(Device &);

// 请求获取等离子气体箱的相关参数
bool Query_GC_Parameter(GC_Parameter &);

// 发命令，设置参数
bool Command_Set_GC_Parameter();

// 发命令设置数据集合
bool Command_Set_GC_Dataset();

</pre>

* 调高器类HC

* 枪头转换器ATChanger

* 冷却器Cooling

* 报文解析器Analysis

* 消息 Messages
** 设备 Device
*** 设备类型 Device Type
*** 设备地址 Device Address
*** 版本Version
** 针对不同设备的参数 Parameter，不区分厂家，按照同种设备设计。
*** 等离子电源参数PS_Parameter
<pre>
|_.memory area |_.content                        |_.data type |_.remark                                                  |
| values[0]    | actual value cutting current    | UInt16     | 1 = 1 A                                                  |
| values[1]    | actual value cutting voltage    | UInt16     | 1 = 1 V                                                  |
| values[2]    | reference value cutting current | UInt16     | 1 = 1 A                                                  |
| values[3]    | reference value corner current  | UInt16     | 1 = 1 A                                                  |
| values[4]    | time pre flow gas               | UByte      | 1 = 100 ms (If PowerModul HiFocus 600i then 0)           |
| values[5]    | time post flow gas              | UByte      | 1 = 100 ms (If PowerModul HiFocus 600i then 0)           |
| values[6]    | time up slope                   | UByte      | 1 = 10 ms                                                |
| values[7]    | time down slope                 | UByte      | 1 = 10 ms                                                |
| values[8]    | status code                     | UByte      |                                                          |
| values[9]    | last error code                 | UInt16     |                                                          |
| values[10]   | time of cuts                    | UInt16     | 1 = 1 s                                                  |
| values[11]   | number of cuts                  | UInt16     |                                                          |
| values[12]   | number of arc interruptions     | UInt16     |                                                          |
| values[13]   | digital inputs 1                | UByte      |                                                          |
| values[14]   | digital inputs 2                | UByte      |                                                          |
| values[15]   | warning code                    | UByte      | (HiFocus 280i, 360i, 440i otherwise 0)                   |
| values[16]   | digital signals                 | UByte      | (HiFocus 280i, 360i, 440i from Version 3.00 otherwise 0) |
| values[17]   | lowering of corner current	 | UByte      | 1 = 1 %                                                  |
</pre>
*** 气体箱参数GC_Parameter
<pre>
|_.memory area |_.content                                        |_.data type |_.remark           |
| values[0]    | gas code hex                                    | UInt16     |                   |
| values[1]    | reference value scale values plasma gas 1 (PG1) | UInt16     | 1 = 1 scale value |
| values[2]    | reference value scale values plasma gas 2 (PG2) | UInt16     | 1 = 1 scale value |
| values[3]    | reference value scale values plasma gas 3 (PG3) | UInt16     | 1 = 1 scale value |
| values[4]    | reference value scale values swirl gas 1 (WG1)  | UInt16     | 1 = 1 scale value |
| values[5]    | reference value scale values swirl gas 2 (WG2)  | UInt16     | 1 = 1 scale value |
| values[6]    | special code hex                                | UInt16     |                   |
| values[7]    | reference value cutting current                 | UInt16     | 1 = 1 A           |
| values[8]    | reference value cutting pressure                | UInt16     | 1 = 0.1 bar       |
| values[9]    | status code                                     | UInt16     |                   |
| values[10]   | error code                                      | UInt16     |                   |
| values[2]    | reference value pressure plasma gas 2 (PG2)     | UInt16     | 1 = 0.1 bar       |
| values[3]    | reference value pressure plasma gas 3 (PG3)     | UInt16     | 1 = 0.1 bar       |
| values[4]    | reference value pressure swirl gas 1 (WG1)      | UInt16     | 1 = 0.1 bar       |
| values[5]    | reference value pressure swirl gas 2 (WG2)      | UInt16     | 1 = 0.1 bar       |
</pre>
*** 调高器参数HC_Parameter
*** 自动枪头转换器参数ATC_Parameter
*** 冷却器参数Cooling_Parameter

* 协议 Protocol
** 帧Protocol frame
** 组包 PackagingMessage
** 解包 UnPackingMessage

* CRC校验