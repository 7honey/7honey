<p align="center">
  <a href="./projects/latent-flow-matching/README.md"><img src="./assets/cover.svg" width="100%" alt="脉枫 · 7honey　条件流匹配的三帧合成点云"></a>
</p>

<p align="center">
  <a href="./README.en.md">English</a>&ensp; · &ensp;<a href="#公开作品">公开作品</a>&ensp; · &ensp;<a href="#研究与工程">研究与工程</a>&ensp; · &ensp;<a href="https://7honey.github.io/">个人博客</a>&ensp; · &ensp;<a href="https://github.com/7honey/learning/blob/main/unit1/01_introduction_to_diffusers.ipynb">Notebook</a>
</p>

你好，我是**脉枫**。我用 PyTorch 研究图像生成和模型隐私，也喜欢用 JavaScript 做交互图形，比如让一棵由粒子组成的树随鼠标转动。

<p align="center">
  <img src="./assets/python.svg" height="29" alt="Python">
  <img src="./assets/pytorch.svg" height="29" alt="PyTorch">
  <img src="./assets/huggingface.svg" height="29" alt="Hugging Face">
  <img src="./assets/numpy.svg" height="29" alt="NumPy">
  <img src="./assets/jupyter.svg" height="29" alt="Jupyter">
  <img src="./assets/javascript.svg" height="29" alt="JavaScript">
</p>

## 公开作品

### [KazeTV 风影](https://github.com/7honey/KazeTV)

我把电视剧、番剧和短剧放进同一个片库。搜一次片名，KazeTV 就会[并行查询多个片源](https://github.com/7honey/KazeTV/blob/v1.0.0/src/server/engines/aggregator.ts#L122-L146)，把同名结果合在一起。电脑上看到一半，手机[同步进度](https://github.com/7honey/KazeTV/blob/v1.0.0/src/shared/syncMerge.ts#L50-L66)后就能接着看。出门前还可以缓存几集，路上离线观看。

**[下载安装包](https://github.com/7honey/KazeTV/releases/latest)** · Windows / Android / iOS / Linux（iOS 需自行签名）

### [从噪声到蝴蝶](https://github.com/7honey/learning/blob/main/unit1/01_introduction_to_diffusers.ipynb)

跟着 [Hugging Face 扩散模型课程](https://github.com/huggingface/diffusion-models-class/tree/main/unit1)，我用蝴蝶照片训练了两个无条件扩散模型。训练时让 U-Net 预测加入照片的噪声，采样时从纯噪声出发，逐步生成翅膀的轮廓和纹理。

| 模型权重 | 训练代码 | 轮数 | 噪声调度 |
| --- | --- | ---: | --- |
| [32 × 32](https://huggingface.co/ffiyy/sd-class-butterflies-32) | [PyTorch 训练循环](https://colab.research.google.com/github/7honey/learning/blob/main/unit1/01_introduction_to_diffusers.ipynb#scrollTo=vbcdWagYs7tc) | 30 | 余弦 |
| [64 × 64](https://huggingface.co/ffiyy/sd-class-butterflies-64) | [Accelerate 脚本](https://colab.research.google.com/github/7honey/learning/blob/main/unit1/01_introduction_to_diffusers.ipynb#scrollTo=VOWORe9htIBI) | 50 | 线性 |

### 在 Canvas 上画一棵立体的树

我用 3,500 个粒子组成树冠，让鼠标横向移动控制旋转角度。每一帧，先[把三维坐标投影到画布上](https://github.com/7honey/7honey.github.io/blob/825f14444d0bec621e379aac1c79a39f240bf84a/Christmas_tree/Christmas_tree.html#L265-L277)，再[按深度从远到近绘制](https://github.com/7honey/7honey.github.io/blob/825f14444d0bec621e379aac1c79a39f240bf84a/Christmas_tree/Christmas_tree.html#L741-L781)，让前景的枝叶自然遮住后方的粒子。

## 研究与工程

我把九个项目整理成图文笔记，用合成示例说明方法和判断依据。页首的三帧点云来自[潜空间流匹配](./projects/latent-flow-matching/README.md)，展示同一批起点怎样走向两个目标分布。

<table>
  <tr>
    <td width="21%" align="center" valign="middle"><a href="./projects/agent-tool-audit/README.md"><img src="./projects/agent-tool-audit/preview.svg" width="158" alt="智能体工具调用安全"></a></td>
    <td valign="middle"><a href="./projects/agent-tool-audit/README.md"><strong>智能体工具调用安全</strong></a>&ensp;·&ensp;<a href="https://github.com/7honey/agent-tool-audit">源码</a><br>回放同一次调用的意图、审批和参数快照，定位审批撤销或归档目的地被改动的环节。</td>
  </tr>
  <tr>
    <td width="21%" align="center" valign="middle"><a href="./projects/multimodal-sentiment/README.md"><img src="./projects/multimodal-sentiment/preview.svg" width="158" alt="多模态情感分析"></a></td>
    <td valign="middle"><a href="./projects/multimodal-sentiment/README.md"><strong>多模态情感分析</strong></a>&ensp;·&ensp;<a href="https://github.com/7honey/multimodal-sentiment">源码</a><br>按词对齐文本、语音和视频，用片段遮挡与 Shapley 值解释各模态对预测的贡献。</td>
  </tr>
  <tr>
    <td width="21%" align="center" valign="middle"><a href="./projects/visual-redaction-eval/README.md"><img src="./projects/visual-redaction-eval/preview.svg" width="158" alt="文档与图像脱敏评估"></a></td>
    <td valign="middle"><a href="./projects/visual-redaction-eval/README.md"><strong>文档与图像脱敏评估</strong></a>&ensp;·&ensp;<a href="https://github.com/7honey/visual-redaction-eval">源码</a><br>固定处理区域，比较纯色遮挡和马赛克，考察整图 PSNR 对页边距与局部细节的敏感性。</td>
  </tr>
  <tr>
    <td width="21%" align="center" valign="middle"><a href="./projects/latent-flow-matching/README.md"><img src="./projects/latent-flow-matching/preview.svg" width="158" alt="潜空间流匹配"></a></td>
    <td valign="middle"><a href="./projects/latent-flow-matching/README.md"><strong>潜空间流匹配</strong></a>&ensp;·&ensp;<a href="https://github.com/7honey/latent-flow-matching">源码</a><br>拟合条件速度场，改变积分步数和采样种子，用质心、平均半径和象限覆盖比较样本分布。</td>
  </tr>
  <tr>
    <td width="21%" align="center" valign="middle"><a href="./projects/privacy-defense-eval/README.md"><img src="./projects/privacy-defense-eval/preview.svg" width="158" alt="模型隐私防御评估"></a></td>
    <td valign="middle"><a href="./projects/privacy-defense-eval/README.md"><strong>模型隐私防御评估</strong></a>&ensp;·&ensp;<a href="https://github.com/7honey/privacy-defense-eval">源码</a><br>逐样本比较防御前后的任务表现与匹配结果，找出整体命中率掩盖的变化。</td>
  </tr>
  <tr>
    <td width="21%" align="center" valign="middle"><a href="./projects/tube-cutting-optimizer/README.md"><img src="./projects/tube-cutting-optimizer/preview.svg" width="158" alt="异形管下料优化"></a></td>
    <td valign="middle"><a href="./projects/tube-cutting-optimizer/README.md"><strong>异形管下料优化</strong></a>&ensp;·&ensp;<a href="https://github.com/7honey/tube-cutting-optimizer">源码</a><br>用动态规划和 CP-SAT 安排跨批次余料复用，依次优化用料、共切和换型。</td>
  </tr>
  <tr>
    <td width="21%" align="center" valign="middle"><a href="./projects/audio-inference-checks/README.md"><img src="./projects/audio-inference-checks/preview.svg" width="158" alt="音频推理环境部署"></a></td>
    <td valign="middle"><a href="./projects/audio-inference-checks/README.md"><strong>音频推理环境部署</strong></a>&ensp;·&ensp;<a href="https://github.com/7honey/audio-inference-checks">源码</a><br>用正负脉冲检验 WAV 读写，核对 CPU 和 CUDA 上的一维卷积结果。</td>
  </tr>
  <tr>
    <td width="21%" align="center" valign="middle"><a href="./projects/model-inversion-eval/README.md"><img src="./projects/model-inversion-eval/preview.svg" width="158" alt="模型反演基线复现"></a></td>
    <td valign="middle"><a href="./projects/model-inversion-eval/README.md"><strong>模型反演基线复现</strong></a>&ensp;·&ensp;<a href="https://github.com/7honey/model-inversion-eval">源码</a><br>核对预处理与样本编号，重算 Top-k，比较按样本和按类别平均的差异。</td>
  </tr>
  <tr>
    <td width="21%" align="center" valign="middle"><a href="./projects/distillation-resistance/README.md"><img src="./projects/distillation-resistance/preview.svg" width="158" alt="大模型反蒸馏评估"></a></td>
    <td valign="middle"><a href="./projects/distillation-resistance/README.md"><strong>大模型反蒸馏评估</strong></a>&ensp;·&ensp;<a href="https://github.com/7honey/distillation-resistance">源码</a><br>结合通道归因和局部消融，分别观察教师任务能力、学生分类表现和软标签拟合误差。</td>
  </tr>
</table>

---

固定模型和随机种子，逐步减少采样步数，蝴蝶翅膀上的哪些细节会最先消失？欢迎在 [learning 的 Issues](https://github.com/7honey/learning/issues) 分享你的观察。
