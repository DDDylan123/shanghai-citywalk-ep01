# 梧桐区 Citywalk ｜ EP.01　冰美式
首次载入请等候进度提示消失。离线时请将 index.html 与 district.js 放在同一目录，使用近期版本的 Chrome、Edge 或 Safari。需 WebGL 2 和 DecompressionStream。手机建议横屏。
- 电脑用 WASD、方向键与鼠标，按 Shift 加速步行，按 E 骑车、停车或进店。H 切换净屏，M 回到首页。
- 手机左摇杆移动，右侧滑动调整视角，靠近目标点按动作按钮。净屏后双击可恢复。
- 自由漫游可以靠近骑楼，随时切换主线。看短片会自动运行整段剧情。手动任务没有限时。
- 本集以武康大楼为取景参考。周边道路、路口、店铺和路线均为虚构，未复原上海路网，不提供真实地点导航。

## 取景和制作
武康大楼为程序建模，骑楼、弧面、阳台及窗框等由 Blender 生成网格，游戏以量化几何数据载入。参考资料没有用作墙面贴图。
- [上海市文旅推广网](https://www.meet-in-shanghai.net/cn/xuhui-district/wukang-building-609931/) 与 [街角实景照片集](https://commons.wikimedia.org/wiki/Category:Wukang_Mansion)
- [OpenStreetMap 街区](https://www.openstreetmap.org/#map=19/31.20627/121.4337)、[安福路实拍](https://anniehoa.com/China/Anfu/index.html)
- [Poly Haven Asphalt 02](https://polyhaven.com/a/asphalt_02)、[Autumn Park](https://polyhaven.com/a/autumn_park) 的 CC0 路面材质与环境光，实时版对 HDR 做降采样与冷色分级。
- Innerscene 公开 CC0 模型经程序处理、调整材质与实例化，人物包括 [Daniel](https://www.innerscene.com/tools/library/3d-parts/daniel-3d-person-standing-casual-f788af5a)、[Maya](https://www.innerscene.com/tools/library/3d-parts/relaxed-walk-maya-3d-person-animated-2c6669a2)、[Sam](https://www.innerscene.com/tools/library/3d-parts/relaxed-walk-sam-3d-person-animated-732f1206)、[Crossing Step](https://www.innerscene.com/tools/library/3d-parts/crossing-step-3d-person-walking-4235c1bb)，车辆为 [Sedan](https://www.innerscene.com/tools/library/3d-parts/sedan-car-42109739)。店员共用角色底模并追加骨骼、服装和表情处理。
- [Three.js](https://github.com/mrdoob/three.js) r160 和附加加载器采用 MIT 许可，许可正文见 index.html。招牌字样和界面为本作制作。
- 音乐和环境音由程序合成，普通话使用系统合成音。独立的沪语预览采用 [CjangCjengh 上海话语音模型](https://github.com/CjangCjengh/TTSModels)，限非商业用途。网页不包含沪语音轨。
