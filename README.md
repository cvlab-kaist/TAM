<div align="center">

# Track Action Model

### Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy

[![Project Page](https://img.shields.io/badge/Project-Page-907CC5)](https://cvlab-kaist.github.io/TAM)
[![arXiv](https://img.shields.io/badge/arXiv-2612.22942-b31b1b)](https://arxiv.org/abs/2612.22942)
[![Paper PDF](https://img.shields.io/badge/Paper-PDF-4B575E)](https://arxiv.org/pdf/2612.22942)

[Jini Yang](https://sheep1283.github.io/)<sup>1</sup>,
[Chenglin Cui](https://lin3-cc.github.io/)<sup>2</sup>,
[Seungryong Kim](https://cvlab.kaist.ac.kr/)<sup>1†</sup>,
[Changjae Oh](https://cj-oh.github.io/index.html)<sup>2†</sup>

<sup>1</sup>KAIST AI &nbsp;&nbsp; <sup>2</sup>Queen Mary University of London

<sup>†</sup>Corresponding author

</div>

<div align="center">
  <a href="https://cvlab-kaist.github.io/TAM"><img src="assets/teaser.gif" alt="Track Action Model preview. Open the project page." width="100%"></a>
</div>

Track Action Model (TAM) turns a pretrained video-diffusion 3D point tracker into a robot manipulation policy. From a single RGB-D observation and an instruction, TAM learns dense 3D scene motion and robot actions jointly, and its action head reads the motion latents at task-relevant points to predict the full sequence of robot poses and gripper commands.

Trained only on synthetic data, TAM transfers zero-shot to real-world tasks with occlusion, distractors, and pouring. With ten demonstrations, it learns new tasks and adapts to layouts the demonstrations never showed. See the videos and interactive 3D results on the [project page](https://cvlab-kaist.github.io/TAM).

## News

- **2026.12** — The paper is available on [arXiv](https://arxiv.org/abs/2612.22942).
- **2026.12** — The [project page](https://cvlab-kaist.github.io/TAM) is live.

## Code

We're preparing the code and dataset for release. Star the repo to stay tuned!

## Built on

- [TrackCraft3R](https://github.com/cvlab-kaist/TrackCraft3r) — the video-diffusion 3D point tracker that TAM starts from.

## Citation

```bibtex
@misc{yang2026trackactionmodelrepurposing,
      title={Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy},
      author={Jini Yang and Chenglin Cui and Seungryong Kim and Changjae Oh},
      year={2026},
      eprint={2612.22942},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2612.22942},
}
```
