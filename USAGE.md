# 使用说明

## 浏览器调用

打开 index.html，在开发者工具的控制台中逐条运行。保留原接口名 `MilkFrog`，方便已有调用方直接使用。

```js
MilkFrog.playEmotion('laughing')                  // 播放一次
MilkFrog.play('listen', {loop: true})            // 持续倾听
MilkFrog.play('talk', {emotion: 'happy', loop: true})
MilkFrog.receive({type: 'llm', emotion: 'angry'}) // 说话中换表情
MilkFrog.setMouth(0.8)                           // 开合度 0～1
MilkFrog.setMouth(null)                          // 恢复模拟口型
MilkFrog.playScene('nl_reply1.raw')
console.log(MilkFrog.state)
MilkFrog.play('idle')
```

在浏览器地址栏的文件名后追加 `?display&action=talk&emotion=happy&loop` 可隐藏控件并循环演示。单独看表情用 `?display&emotion=loving`。去掉 `loop` 参数即可取消循环。

| 接口 | 可用字段 |
| --- | --- |
| 表情 MilkFrog.emotions | neutral 平静、happy 开心、laughing 大笑、funny 笑出眼泪、sad 难过、angry 生气、crying 哭泣 |
| | loving 喜爱、embarrassed 尴尬、surprised 惊讶、shocked 震惊、thinking 思考、winking 单眼眨眼、cool 耍酷 |
| | relaxed 放松、delicious 馋嘴、kissy 亲亲、confident 自信、sleepy 困倦、silly 搞怪、confused 困惑 |
| 动作 MilkFrog.actions | idle、front、side、laugh、look、blink、walk、jump、listen、think、talk、sleep、happy、sad、surprise、shy |

## ESP32

仓库提供浏览器演示。固件端需要接入现有显示驱动和 MCP 服务。下面以 240×240 黑底屏为例，先用一张静态图验证显示链路。

### 1. 导出当前画面

在页面中选好动作，在控制台运行下面的代码。每次运行截取当前一帧。可修改文件名、尺寸和小端开关以匹配固件。

```js
async function saveFrame(name = 'nl_laugh.raw', size = 240, littleEndian = true) {
  const svg = new XMLSerializer().serializeToString(document.querySelector('svg'))
  const img = new Image()
  img.src = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svg)
  await img.decode()
  const canvas = document.createElement('canvas')
  canvas.width = canvas.height = size
  const ctx = canvas.getContext('2d')
  ctx.fillStyle = 'black'
  ctx.fillRect(0, 0, size, size)
  ctx.drawImage(img, 0, 0, size, size)
  const pixels = ctx.getImageData(0, 0, size, size).data
  const raw = new DataView(new ArrayBuffer(size * size * 2))
  for (let i = 0; i < pixels.length; i += 4) {
    const rgb = ((pixels[i] & 248) << 8) | ((pixels[i+1] & 252) << 3) | (pixels[i+2] >> 3)
    raw.setUint16(i / 2, rgb, littleEndian)
  }
  const a = document.createElement('a')
  a.href = URL.createObjectURL(new Blob([raw]))
  a.download = name
  a.click()
  setTimeout(() => URL.revokeObjectURL(a.href), 5000)
}
MilkFrog.playEmotion('laughing', {loop: true})
setTimeout(() => saveFrame(), 700)
```

### 2. 放入固件并显示

- 检查单帧为 115,200 字节，无文件头，从左到右逐行排列。按项目已有方式放入资源分区或文件系统，重新打包并烧录对应资源。
- 在显示任务中打开文件，每次读取 240 × 2 字节，用驱动的矩形绘制接口写到第 y 行，重复 240 行。读不满一行就中止。使用异步 DMA 时等传输完成再复用缓冲区。
- 颜色异常先检查字节序和 RGB/BGR 设置。画面错行检查宽度和行跨度。先确认单帧正确，再按定时器轮播多帧。10 帧原始图需 1,152,000 字节，空间紧张时可复用身体底图，只刷新眼睛和嘴部区域。

页面的 9 个场景名用于预览，仓库未附带 raw 文件。`nl_idle.raw` 对应待机，`nl_laugh.raw` 对应大笑。`nl_reply1.raw` 到 `nl_reply7.raw` 依次演示 happy、confident、thinking、loving、cool、surprised、relaxed。回答顺序可按实际固件调整。

### 3. 对接小智和 MCP

将现有 MCP 表情工具与小智消息处理函数接到同一个显示队列。例如收到 `{"type":"llm","emotion":"happy"}` 时，查表找到 happy 的帧组并切换播放。未知字段回退到 neutral。工具名和参数沿用原固件定义。

语音开始时切换到说话动作，按音量选择闭口、半开或张口帧。语音结束时清除口型控制并回到待机。测试连续切换时，确保上一段动画的结束回调不会打断新动作。
