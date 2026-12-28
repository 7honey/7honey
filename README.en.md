<p align="center">
  <a href="./projects/latent-flow-matching/README.en.md"><img src="./assets/cover.svg" width="100%" alt="7honey · 脉枫 — conditional flow matching on synthetic points"></a>
</p>

<p align="center">
  <a href="./README.md">中文</a>&ensp; · &ensp;<a href="#public-work">Public work</a>&ensp; · &ensp;<a href="#research-and-engineering">Research and engineering</a>&ensp; · &ensp;<a href="https://7honey.github.io/">Blog</a>&ensp; · &ensp;<a href="https://github.com/7honey/learning/blob/main/unit1/01_introduction_to_diffusers.ipynb">Notebook</a>
</p>

I’m **7honey** (脉枫). I study image generation and model privacy with PyTorch. I also write interactive graphics in JavaScript, from point projections to a tree that turns with the mouse.

<p align="center">
  <img src="./assets/python.svg" height="29" alt="Python">
  <img src="./assets/pytorch.svg" height="29" alt="PyTorch">
  <img src="./assets/huggingface.svg" height="29" alt="Hugging Face">
  <img src="./assets/numpy.svg" height="29" alt="NumPy">
  <img src="./assets/jupyter.svg" height="29" alt="Jupyter">
  <img src="./assets/javascript.svg" height="29" alt="JavaScript">
</p>

## Public work

### [KazeTV 风影](https://github.com/7honey/KazeTV)

I built KazeTV to keep TV series, anime and short dramas in one library. A single search [queries multiple sources in parallel](https://github.com/7honey/KazeTV/blob/v1.0.0/src/server/engines/aggregator.ts#L122-L146) and groups results by title. I can pause on my laptop, [sync my progress](https://github.com/7honey/KazeTV/blob/v1.0.0/src/shared/syncMerge.ts#L50-L66) and pick up on my phone, or save a few episodes to watch offline.

**[Download installers](https://github.com/7honey/KazeTV/releases/latest)** · Windows / Android / iOS / Linux (sign the iOS app before installing)

### [Generating butterflies with DDPM](https://github.com/7honey/learning/blob/main/unit1/01_introduction_to_diffusers.ipynb)

I trained two unconditional diffusion models on butterfly images while working through the [Hugging Face course](https://github.com/huggingface/diffusion-models-class/tree/main/unit1). A U-Net learns to predict the added noise. Sampling starts with noise and gradually reveals wing shapes and markings.

| Model weights | Training code | Epochs | Noise schedule |
| --- | --- | ---: | --- |
| [32 × 32](https://huggingface.co/ffiyy/sd-class-butterflies-32) | [PyTorch loop](https://colab.research.google.com/github/7honey/learning/blob/main/unit1/01_introduction_to_diffusers.ipynb#scrollTo=vbcdWagYs7tc) | 30 | Cosine |
| [64 × 64](https://huggingface.co/ffiyy/sd-class-butterflies-64) | [Accelerate script](https://colab.research.google.com/github/7honey/learning/blob/main/unit1/01_introduction_to_diffusers.ipynb#scrollTo=VOWORe9htIBI) | 50 | Linear |

### A 3D tree on a 2D canvas

I built the canopy from 3,500 particles. Moving the mouse rotates the tree. Each frame, I [project the points onto the canvas](https://github.com/7honey/7honey.github.io/blob/825f14444d0bec621e379aac1c79a39f240bf84a/Christmas_tree/Christmas_tree.html#L265-L277) and [draw them back to front](https://github.com/7honey/7honey.github.io/blob/825f14444d0bec621e379aac1c79a39f240bf84a/Christmas_tree/Christmas_tree.html#L741-L781) so nearby branches obscure distant ones.

## Research and engineering

These nine illustrated notes describe the methods I use and the questions they address. Each figure uses a synthetic example. The header follows the same initial points through [two conditional flows](./projects/latent-flow-matching/README.en.md).

<table>
  <tr>
    <td width="21%" align="center" valign="middle"><a href="./projects/agent-tool-audit/README.en.md"><img src="./projects/agent-tool-audit/preview.svg" width="158" alt="Agent tool safety"></a></td>
    <td valign="middle"><a href="./projects/agent-tool-audit/README.en.md"><strong>Agent tool safety</strong></a>&ensp;·&ensp;<a href="https://github.com/7honey/agent-tool-audit">Code</a><br>I replay intent, approval and call records to locate a changed destination or a revoked approval.</td>
  </tr>
  <tr>
    <td width="21%" align="center" valign="middle"><a href="./projects/multimodal-sentiment/README.en.md"><img src="./projects/multimodal-sentiment/preview.svg" width="158" alt="Multimodal sentiment analysis"></a></td>
    <td valign="middle"><a href="./projects/multimodal-sentiment/README.en.md"><strong>Multimodal sentiment analysis</strong></a>&ensp;·&ensp;<a href="https://github.com/7honey/multimodal-sentiment">Code</a><br>I align words, speech and visual cues, then combine segment occlusion with Shapley values to explain a prediction.</td>
  </tr>
  <tr>
    <td width="21%" align="center" valign="middle"><a href="./projects/visual-redaction-eval/README.en.md"><img src="./projects/visual-redaction-eval/preview.svg" width="158" alt="Visual redaction"></a></td>
    <td valign="middle"><a href="./projects/visual-redaction-eval/README.en.md"><strong>Visual redaction</strong></a>&ensp;·&ensp;<a href="https://github.com/7honey/visual-redaction-eval">Code</a><br>I compare solid masking and pixelation, holding the crop fixed while measuring how page margins affect PSNR.</td>
  </tr>
  <tr>
    <td width="21%" align="center" valign="middle"><a href="./projects/latent-flow-matching/README.en.md"><img src="./projects/latent-flow-matching/preview.svg" width="158" alt="Latent flow matching"></a></td>
    <td valign="middle"><a href="./projects/latent-flow-matching/README.en.md"><strong>Latent flow matching</strong></a>&ensp;·&ensp;<a href="https://github.com/7honey/latent-flow-matching">Code</a><br>I fit a conditional velocity field and compare sample location, spread and coverage across step counts and seeds.</td>
  </tr>
  <tr>
    <td width="21%" align="center" valign="middle"><a href="./projects/privacy-defense-eval/README.en.md"><img src="./projects/privacy-defense-eval/preview.svg" width="158" alt="Privacy defense evaluation"></a></td>
    <td valign="middle"><a href="./projects/privacy-defense-eval/README.en.md"><strong>Privacy defense evaluation</strong></a>&ensp;·&ensp;<a href="https://github.com/7honey/privacy-defense-eval">Code</a><br>I pair task and match outcomes before and after a defense to find changes that cancel in the aggregate.</td>
  </tr>
  <tr>
    <td width="21%" align="center" valign="middle"><a href="./projects/tube-cutting-optimizer/README.en.md"><img src="./projects/tube-cutting-optimizer/preview.svg" width="158" alt="Tube cutting optimization"></a></td>
    <td valign="middle"><a href="./projects/tube-cutting-optimizer/README.en.md"><strong>Tube cutting optimization</strong></a>&ensp;·&ensp;<a href="https://github.com/7honey/tube-cutting-optimizer">Code</a><br>I use dynamic programming and CP-SAT to minimize new bars, maximize shared-cut savings and reduce changeovers in that order.</td>
  </tr>
  <tr>
    <td width="21%" align="center" valign="middle"><a href="./projects/audio-inference-checks/README.en.md"><img src="./projects/audio-inference-checks/preview.svg" width="158" alt="Audio inference checks"></a></td>
    <td valign="middle"><a href="./projects/audio-inference-checks/README.en.md"><strong>Audio inference checks</strong></a>&ensp;·&ensp;<a href="https://github.com/7honey/audio-inference-checks">Code</a><br>I use signed impulses to check PCM conversion and compare a convolution across Python, PyTorch CPU and CUDA.</td>
  </tr>
  <tr>
    <td width="21%" align="center" valign="middle"><a href="./projects/model-inversion-eval/README.en.md"><img src="./projects/model-inversion-eval/preview.svg" width="158" alt="Model inversion evaluation"></a></td>
    <td valign="middle"><a href="./projects/model-inversion-eval/README.en.md"><strong>Model inversion evaluation</strong></a>&ensp;·&ensp;<a href="https://github.com/7honey/model-inversion-eval">Code</a><br>I validate preprocessing tags, evaluator IDs and sample alignment before recomputing micro and macro Top-k accuracy.</td>
  </tr>
  <tr>
    <td width="21%" align="center" valign="middle"><a href="./projects/distillation-resistance/README.en.md"><img src="./projects/distillation-resistance/preview.svg" width="158" alt="Distillation resistance"></a></td>
    <td valign="middle"><a href="./projects/distillation-resistance/README.en.md"><strong>Distillation resistance</strong></a>&ensp;·&ensp;<a href="https://github.com/7honey/distillation-resistance">Code</a><br>I ablate one teacher channel at a time and compare teacher utility, student accuracy and soft-label fidelity.</td>
  </tr>
</table>

---

Which wing details disappear first when you hold the model and seed fixed and reduce the sampling steps? [Share a result or a question](https://github.com/7honey/learning/issues).
