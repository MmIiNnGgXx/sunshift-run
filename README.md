# 逆光线 · SUNSHIFT

最后一个弯道前，还剩半格电。要用它冲刺，还是留着救下一次失误？

**[立即开跑](https://mmiinnggxx.github.io/sunshift-run/)**　[实机片段](https://mmiinnggxx.github.io/personal-website/portfolio-2026/assets/sunshift.mp4)　[作品集](https://mmiinnggxx.github.io/personal-website/portfolio-2026/#games)

![落日跨海桥上的橙色跑车准备从车流间超越](gameplay.jpg)

## 第一圈

这是一个单人 3D 公路竞速原型。车会自己加速，先专心看前车。跟车蓄电，贴着车侧超越能多充 25%。按住空格消耗电量超频。碰撞时如果还留有 50% 电，会自动回到约两秒前，计时继续。电量不足时碰撞会损失一点车况。

| 赛道 | 目标 |
| --- | --- |
| 落日跨海桥 | 练习跟车、变道和擦身 |
| 海底光廊 | 出隧道时找到超频的空隙 |
| 夜幕高架 | 在密集车流中追赶自己的最佳影车 |
| 无限公路 | 尽量跑远，刷新距离纪录 |

**键盘**　A / D 或左右键转向，S 制动，空格超频，P 暂停，R 重跑，C 换镜头，F 全屏。手机可同时按住方向和超频按钮。

## 实现与边界

计时赛使用固定车流，每秒模拟 60 步。保存一局的操作序列后，可以用相同初始条件重演比赛，再把个人最佳路线显示在下一圈里。渲染使用 Three.js 与 WebGL 2，声音由 Web Audio 合成，天空使用生成插画。

本仓库提供可直接玩的单文件版本。下载 [index.html](https://raw.githubusercontent.com/MmIiNnGgXx/sunshift-run/main/index.html) 后可离线打开。Three.js 的 MIT 许可保留在文件内。存档仅留在当前浏览器，离线和在线分开。

开发时使用 AI 辅助编程。实机短片由自动输入驱动，已静音。三条计时赛道各八组车流测试中，避让和贴车超频脚本都完成了 24 局。脚本能直接读车距，这些成绩不能预测真人表现。
