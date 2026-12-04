
# QBOX V2 MIDI Editor

在线编辑器：<https://batecam79.github.io/qbox-midi-editor/>

使用支持 Web MIDI / SysEx 的 Chrome，将 QBOX V2 切换到 USB-MIDI 模式，点击连接并授权。唯一设备会自动读取六个按键；多个设备需选择同一台设备的输入与输出端口。

## 配置与界面

- 六键分别支持 Note、Control Change、Program Change 和 MIDI Show Control，各类型参数独立保留，逐键读取和保存。
- 与设备 OSC 页面统一黑底渐变、紧凑品牌栏、两列参数、语言选择器及按钮反馈。
- Chrome 下拉弹窗与控件等宽对齐，使用深蓝/青色及统一悬停高亮；其他浏览器保留原生弹窗。
- 数字角标跳转至页底解释并高亮对应条目，支持中英文和键盘操作。
- 未保存编辑以黄色卡片、保存按钮及顶部重读提示标识；改回已读取的原值会清除提示。逐键操作结果显示于对应卡片。
- 顶部连接/重读反馈宽屏位于按钮下方，窄屏位于右侧。重连保留未保存编辑；单键读取会放弃该键草稿。

页面通过 USB-MIDI SysEx 读写配置，不向服务器上传配置。MIDI 与设备 OSC 配置独立存储。MSC ALL_OFF 可能关闭目标设备输出，请勿在正式演出中测试。保存时须释放对应实体按键。

设备热点版本由固件提供，本仓库在线页面仍使用 USB-MIDI，不依赖热点。

## 回归测试

在仓库根目录运行：

```sh
python3 -m http.server 8000
```

使用 Chrome 打开 <http://127.0.0.1:8000/tests/test_midi_page.html>，结果应为 `PASS`。测试模拟 MIDI 设备，不读写真实设备。
