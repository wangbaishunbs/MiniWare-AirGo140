# AirGo140 Web Control（网页版控制台）

逆向自 MINIWARE 官方 Android App **2.7.1**（Flutter/Dart AOT，通过 blutter 反编译还原协议），
使用 **Web Bluetooth** 在浏览器中直接连接 MINIWARE 设备，**优先适配 AirGo140 热风笔**，
兼容同协议的 MHP50 恒温加热台。

![screenshot](../shot_heat.png)

## 使用方法

1. 用 **Chrome / Edge** 打开 `index.html`（Web Bluetooth 需要 `https://` 或 `localhost` 环境）：
   - 本地起服务：`python -m http.server 8760` → 访问 <http://127.0.0.1:8760/>
   - 或直接双击 `index.html`（file:// 在 Chrome 中同样被视为安全上下文）
2. 设备开机进入蓝牙模式，点击 **连接设备**，选择名为 `AirGo140` / `MINIWARE` 的设备。
3. 没有 设备？点 **模拟设备** 体验完整界面；或访问 `index.html?sim=1&heat=1` 自动演示。

> Web Bluetooth 仅在 Chrome/Edge (桌面 & Android) 可用；iOS Safari 不支持。

### 连接问题排查

- **原版 App 能连，网页版被拒** —— 按顺序检查：
  1. **原版 App 是否还连着设备？** 这类设备同一时间只允许一个 BLE 连接。先在原版 App 里断开连接
     （仅退到后台不算，最好杀掉 App 或关闭手机蓝牙），再点网页版「连接设备」。
  2. **设备要求系统配对**：原版 App 会管理 Android 系统配对（bond），设备很可能强制加密连接。
     请在 Windows「蓝牙和其他设备」→ 添加设备 中配对 AirGo140，配对成功后再点连接；
     若连接时弹出配对请求，点击「配对」即可。
  3. 唤醒设备（按一下按键/插电）并靠近蓝牙适配器。
- **"GATT Server is disconnected. Cannot retrieve services."** —— 设备在连接瞬间断开了链路，
  通常是 AirGo140 **自动休眠**或超出距离。唤醒设备（按一下按键或插上电源）、靠近适配器后重试。
  网页版已内置多层保护：连接自动重试 3 次 → 意外掉线后 8 秒内后台自动重连 4 次 → 都失败才提示手动重连；
  点「连接设备」会优先复连上次的设备（限时 2.5 秒，不影响后续弹出选择框）。
- 连接成功但收不到数据：点调试页的 **读取同步数据**（FFE1）主动拉一次快照。
- 命令发了没反应：确认控制页右上角状态为「已连接」，设备未处于待机锁定。

## 功能

**控制页** —— 对应官方 App 的 AirGo140 控制界面
- 圆形温度表盘：发热丝实时温度（14 号参数，℃×10）、目标温度标记
- 5 种工作模式：自定义 / 通用拆焊 / 大焊点 / 精密小件 / 预热除潮（对应控制码 2/4/6/8/10）
- 目标温度调节（带防抖批量写入）、风量 1~5 档
- 启动/停止加热（停止 = "返回主菜单" 命令 12）
- 状态卡：功率、功率百分比、电压、风扇转速、发热丝电阻、发热丝温度、累计工作时间
- 温度曲线图（目标虚线 + 实时温度）
- 报警条：发热丝故障 / 风机故障 / 启动超时 / 电压异常 / 机体过热
- 界面锁定（滑动解锁）、中英双语

**设置页** —— 对应官方 App 设置项（批量参数帧写入）
- 待机时间、人体感应、PD/DC 功率限制、屏幕亮度、提示音量、
  温度单位 ℃/℉、快速降温、设备语言、屏幕自动熄灭
- 版本信息（通信协议 / 固件 / 硬件）、恢复出厂设置（命令 14）
- 实时参数表（全部 35 个参数）

**调试页**
- 原始帧日志（hex + 解析结果）
- 手动发送原始帧到 FFE1/FFE2
- CRC-32/MPEG-2 计算器、控制帧/批量参数帧构造器
- 协议速查表

## BLE 协议（逆向结果）

```
服务      0000ffe0-0000-1000-8000-00805f9b34fb
特征角色  连接时按属性自动探测（网页版枚举全部特征、按 read/write/notify 属性分配角色）。
          AirGo140 实测布局（真机 HCI 抓包确认，ATT 句柄 0x23/0x26/0x29）：
FFE1      read + write  —— 同步数据快照(GATT 读) + 批量参数写（原版 App 用带应答写）
FFE2      write         —— 控制命令写（原版 App 用带应答写）
FFE3      notify        —— 设备推送（同步/报警/应答/通讯错误）
注意      FFE1 没有 notify 属性！订阅 FFE1 会报 "GATT Error: Not supported."
          （GATT 表属性位声明异常是廉价固件通病，实际能力以操作结果为准）"
```

### 控制命令（12 字节 → FFE2，带应答写）—— 已用真机 HCI 抓包验证
| 字节 | 内容 |
|---|---|
| 0..3  | u32le = 12（帧长） |
| 4..7  | u32le = 命令码（原始 1..7） |
| 8..11 | u32le = 校验和（见下） |

命令码：`1`=自定义 `2`=通用拆焊 `3`=大焊点 `4`=精密小件 `5`=预热/除潮
`6`=返回主菜单(停止) `7`=恢复出厂（设备以相同码应答；`8`=当前状态无法执行）

### 批量参数帧（4n+12 字节 → FFE1，带应答写）—— 已验证
```
[u32le 帧长][u32le 参数个数 n][n × (u16le 值 + u16le 参数ID)][u32le 校验和]
```
（真机抓包示例：调温度 285→290 = `10 00 00 00 | 01 00 00 00 | 22 01 | 0c 00 | 07 b2 cb 12`）

### 设备通知（← FFE3 推送，帧头小端）—— 已用真机流量验证
```
[0..3]  u32le 帧总长
[4..7]  u32le 类型: 1=数据同步 2=报警 3=控制应答 4=通讯错误
类型1:  [8..11]  u32le 参数个数 n
        [12..]   n × ([u16le 值] + [u16le 参数ID])   ← 参数ID = 序号（1..35 直接对应）
        [12+4n]  u32 设备校验和（官方 App 仅记日志不拦截，网页版同）
        总长 = 16 + 4n
类型2:  [8..11] u32le 报警码 (1=发热丝 2=风机 3=启动超时 4=电压 5=机体过热)
类型3:  [8..11] u32le 命令码, [12..15] u32le 值
类型4:  [8..11] u32le 错误码 (2=上次校验出错 4=状态限制 6=无效参数号 8=无效参数值)
待机哨兵: 未加热时 ID24/26/28/30 (当前模式温度/风量/加热状态/功率%) = 60536 (0xEC78)
```
主动拉取同步快照：直接 **GATT 读取 FFE1**（对应官方 App 的 requestSyncData）。

### 校验和（已用真机命令帧 + 同步帧双重验证）
CRC-32/MPEG-2（多项式 `0x04C11DB7`，初值 `0xFFFFFFFF`，不反射），
但**输入为载荷按 32 位字大端字节序重排后的字节**（等价于：逐 u32 字反转后计算），
结果以**小端**存入帧尾。原版 App 反编译代码即 `crc32Mpeg2` 配合
`convertToLittleEndianWords` 的字序转换。

### 参数表（ID：名称 · 单位 · 读写 · 范围）
```
2  communicationVersion       RO        4  appVersion            RO
6  hardwareVersion            RO        8  pdPowerSupply   W     RO  0~140
10 supplyVoltage        mV    RO  0~30000   12 resistance    mΩ    RO  3000~5000
14 heatingWireTemp    ℃×10  RO  0~6000    16 fanSpeed      RPM   RO  0~60000
18 deviceStatus       位字段 RO            20 totalWorkTime 分钟  RO  0~60000
22 currentMode              RW  0~5       24 currentModeTemp ℃   RW  80~450
26 currentModeWindSpeed     RW  1~5       28 heatingStatus       RO  1升温/2恒温/3降温
30 powerPercentage    %     RO  0~100
32/34 自定义 模式温度/风量   RW            36/38 通用拆焊 模式温度/风量 RW
40/42 大焊点 模式温度/风量   RW            44/46 精密小件 模式温度/风量 RW
48/50 预热除潮 模式温度/风量 RW
52 standbyTime 分钟 RW 0~30   54 motionDetection 分钟 RW 0~30
56 temperatureUnit RW 0:℃ 1:℉     58 pdPowerLimit W RW   60 dcPowerLimit W RW
62 quickCooling RW 0/1              64 screenBrightness 级 RW 1~10
66 volume 级 RW 0~5                 68 language RW 0:EN 1:ZH 2:DE 3:RU
70 screenOff RW 0/1
```

## 文件

| 文件 | 说明 |
|---|---|
| `index.html` | 页面结构 |
| `ui.css` | 深色控制台风格样式 |
| `protocol.js` | 协议层：CRC、帧构造/解析、参数字典 |
| `ble.js` | 传输层：Web Bluetooth + 内置模拟设备 |
| `app.js` | 应用逻辑：渲染、交互、图表、调试台 |

## 逆向方法备忘

1. 官方 APK 为 Play 商店 split 包（缺 libapp.so），补齐完整 2.7.1 包后提取 `lib/arm64-v8a/libapp.so`
2. [blutter](https://github.com/worawit/blutter)（Dart 3.10.9）反编译 AOT 快照 → 还原
   `HotAirCommand::buildControlCommand / parseDataSync / parameterDefinitions` 等函数
3. 从 ARM64 汇编 + 对象池常量恢复帧格式、CRC 变体与 35 个参数定义
4. 注意：blutter 输出的 Smi 常量是 tagged 值（真实值 = 显示值 ÷ 2）

仅用于学习与个人设备互联，请勿用于商业用途。
