# 焊王争霸 · PCB 焊接模拟

> 从整流桥焊到 NE555，从空板焊到自己的板子。20 关 PCB 焊接模拟：放元件、翻面拖锡、控温，虚焊还能补救。

**▶ 在线试玩：<https://aaawaguejitan-design.github.io/pcb-solder-sim/>**

## 玩法

- 每关给一张空板和一套元件：先把元件放到正确位置（压到焊盘外或越出板边会提示）
- 翻到背面逐个焊引脚：按住拖动走锡，**焊点在绿色热量区松手**才是好焊点
- 虚焊 / 连锡 → 可以补焊补救，不必重开
- 焊完全部引脚点亮测试，过关
- 20 关递进：整流滤波 → LED 指示 → 跑马灯 → NE555 → 声控开关 → 双音门铃 → 光控报警 → 延时熄灯 → 终极考验
- 每关配电路讲解：这一级电路在干什么、为什么这么接

## 技术

- **单文件 HTML + Canvas**，原生 JS；元件、焊点、热量条都是代码绘制的矢量图形
- 无外部图片依赖，离线可玩；支持鼠标与触屏拖拽
- 关卡数据与电路讲解都写进同一份配置，加关卡不用动渲染代码

## 运行

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080/
```

## 更多作品

[BOM Master](https://github.com/aaawaguejitan-design/bom-master) ·
[方块叠叠乐](https://github.com/aaawaguejitan-design/block-stack) ·
[货柜消除大师](https://github.com/aaawaguejitan-design/container-match) ·
[赛博角斗场](https://github.com/aaawaguejitan-design/cyber-arena) ·
[三十岁之前](https://github.com/aaawaguejitan-design/slg-before-thirty) ·
[文档双语工坊](https://github.com/aaawaguejitan-design/lingua-doc) ·
[对话实时翻译](https://github.com/aaawaguejitan-design/lingua-talk)
