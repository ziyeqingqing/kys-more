# Pig3 (金庸水浒传)

<img src='logo.png' width='20%'/>

All heros in Kam Yung stories - 108 brothers and sisters

这是小小猪的第三部作品《金庸水浒传》的源代码。

<img src='13.png'/>

## 推荐版本

本项目后续开发与使用均推荐 C++ 版。Pascal 版仅保留作为历史实现和参考，不再推荐新用户使用。

## C++ version

几乎所有代码都是 Github Copilot 从 Pascal 版本翻译的，只有少量手工修正。目前没发现什么明显的 bug，如果有的话也可以直接用 AI 参考 Pascal 版本修正。Android 版可以直接用 NDK 来处理。

编译建议参考 kys-pascal 的说明，基本上是一样的。

### AI 标准输入控制

启动 C++ 版时增加 `--stdio` 参数，可通过标准输入逐行控制游戏，便于 AI 或自动化程序驱动已有的图形界面。例如：

```text
kys-pig3-c.exe 0 --stdio
up
stop
enter
state
```

支持的命令为 `up`、`down`、`left`、`right`（也可使用 `w`、`s`、`a`、`d`）、`stop`、`enter`、`space`、`escape`、`tab` 和 `state`。方向命令会持续移动，使用 `stop` 停止；其余按键命令相当于按下一次对应按键。`state` 会从标准输出以 JSON 输出当前区域、场景、事件、战斗编号和大地图坐标。

`--headless` 会隐蔽窗口、跳过开场影片和朗诵，并禁用音频与动画；它会自动启用 stdio，适合自动化试玩。默认不传资源目录参数时使用 `game/`，例如 `kys-pig3-c.exe --headless`。

## Pascal version（不再推荐）

可以使用Lazarus或CodeTyphon编译。需从Pascal-Game-Development的页面找到SDL3的Pascal绑定，放在项目目录下的lib文件夹里。

Android版本需要先用CodeTyphon编译出so文件，再在SDL的java层调用。

## 资源文件

资源文件请在百度网盘，QQ群之类的地方下载。

图片文件的组织实际上与kys-cpp完全一致，故资源可以互相替换。但是目前kys-cpp已经开始高清化路线，故请酌情使用。

## 依赖库

基本上都是SDL，SDL-ttf，SDL-mixer，SDL-image，FFmpeg。因为实际只使用了PNG格式，故不再需要SDL-image。原用于音频播放的Bass已经移除，所以BASS的商业限制也不再是问题了。

## 其他

本工程实际上是kys-pascal（也叫kys-jedisdl）的衍生版本。但是中间经历了非常多的修改，因此现在已经很难说它们之间的关系了。总之，kys-pascal是这个项目的祖先。

本垃圾也曾经在这个游戏的制作中投入了大量精力，所以还是有一定感情的。希望它能给大家带来一些乐趣。

当年招募制作组的时候，很多人说不会Pascal。现在借助AI的帮助，将其完整转换过去，也算是了解了一件心事。不过这个游戏还会再更新吗？估计不会了吧。

## License

The codes are distributed under zlib license.

<img src='12.jpg'/>

