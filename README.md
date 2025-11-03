<div style="display: flex; align-items: center; justify-content: center; gap: 20px; text-align: left;">
  <img src="logo.png" alt="logo" height="100">

  <div>
    <h1 style="font-size: 28px; font-weight: bold; margin: 0;">
      CX-Mind: A Pioneering Multimodal Large Language Model for Interleaved Reasoning in Chest X-ray via Curriculum-Guided Reinforcement Learning
    </h1>

    <br>

    <a href="https://arxiv.org/abs/2508.03733">
      <img src="https://img.shields.io/badge/ArXiv-CXMind-brown?logo=arxiv" alt="Paper">
    </a>
    <a href="https://huggingface.co/SII-JasperLi77/CX-Mind">
      <img src="https://img.shields.io/badge/🤗 huggingface-Model-purple" alt="checkpoint">
    </a>
  </div>
</div>

---

## Table of Contents
- [Overview](#overview)
- [Key Features](#key-features)
- [Repository Layout](#repository-layout)
- [Quick Start](#quick-start)
  - [Environment Setup](#environment-setup)
  - [Use the Released Checkpoint](#use-the-released-checkpoint)
- [Data Preparation](#data-preparation)
- [Training and Evaluation](#training-and-evaluation)
- [Roadmap](#roadmap)
- [Community & Support](#community--support)
- [Star History](#star-history)
- [License](#license)
- [Citation](#citation)

## Overview
CX-Mind is a multimodal large language model (MLLM) designed specifically for chest X-ray understanding. It integrates curriculum-guided reinforcement learning with instruction tuning so the model can perform interleaved visual-textual reasoning, progressively refining its diagnostic hypotheses while grounding them in radiological evidence. The goal of this repository is to make the research artifacts around CX-Mind easily accessible, including the paper, pretrained checkpoints, and (soon) the training and evaluation pipeline.

## Key Features
- **Interleaved reasoning** – jointly reasons over images and text to produce step-by-step diagnostic narratives grounded in visual findings.
- **Curriculum-guided reinforcement learning** – gradually exposes the model to harder reasoning tasks, stabilizing training and improving sample efficiency.
- **Instruction-following alignment** – aligns the model with expert radiology instructions so that outputs remain clinically meaningful.
- **Open resources** – pretrained checkpoints are released via Hugging Face together with detailed documentation for reproducibility.

## Repository Layout
The public repository currently contains the following research artifacts:

```text
├── logo.png      # Project logo used in documentation
├── LICENSE       # Apache 2.0 licence for the project
└── README.md     # Project description and usage guide (this file)
```

> **Note**
> The complete training and evaluation codebase will be released incrementally. Follow the roadmap and repository releases for updates.

## Quick Start

### Environment Setup
The full training stack (to be released) targets Python 3.10+ and PyTorch 2.2 or newer. We recommend creating a dedicated environment so dependencies remain isolated:

```bash
# using conda
conda create -n cxmind python=3.10 pytorch pytorch-cuda -c pytorch -c nvidia
conda activate cxmind

# additional packages will be listed once training code is published
```

If you prefer `pip`, ensure that the environment contains CUDA-enabled PyTorch (if GPU training is required) and the usual vision-language tooling (`transformers`, `torchvision`, `accelerate`, `opencv-python`, etc.).

### Use the Released Checkpoint
You can already explore the CX-Mind checkpoint hosted on Hugging Face. The following snippet shows how to load the weights with `transformers` once the model card dependencies are installed:

```python
from transformers import AutoProcessor, AutoModelForVision2Seq

model_id = "SII-JasperLi77/CX-Mind"
processor = AutoProcessor.from_pretrained(model_id)
model = AutoModelForVision2Seq.from_pretrained(model_id)

# prepare a chest X-ray image and optional textual prompt
inputs = processor(text="Summarize the diagnostic findings.", images="path/to/image.png", return_tensors="pt")
outputs = model.generate(**inputs, max_new_tokens=512)
print(processor.batch_decode(outputs, skip_special_tokens=True)[0])
```

Depending on your setup you may also leverage the `huggingface_hub` CLI to download the weights for offline usage:

```bash
pip install huggingface_hub
huggingface-cli download SII-JasperLi77/CX-Mind --local-dir checkpoints/cxmind
```

## Data Preparation
The forthcoming training scripts will include tooling to parse common chest X-ray datasets (e.g., MIMIC-CXR, CheXpert). While waiting for the official release, we recommend organizing datasets with separate directories for images and structured reports, and preparing instruction-style annotations in JSON/JSONL format:

```json
{
  "image": "images/patient0001/study1.png",
  "instruction": "Describe the cardiothoracic ratio and any pulmonary abnormalities.",
  "response": "Cardiothoracic ratio within normal limits. Mild bilateral interstitial markings..."
}
```

This format aligns with the planned data loader that interleaves textual prompts with image evidence during reinforcement learning.

## Training and Evaluation
Detailed scripts for curriculum design, reinforcement learning loops, and evaluation metrics will be released soon. The initial release will include:

1. **Supervised pretraining** notebooks and scripts for instruction tuning on radiology conversations.
2. **Reinforcement learning** modules implementing curriculum schedules and reward shaping with radiology-specific reward models.
3. **Evaluation utilities** for report-level metrics (BLEU, ROUGE-L) and reasoning-focused measures such as RadGraph alignment and clinical efficacy scores.

Keep an eye on the releases page for updates. Community feedback on desired tooling is welcome—feel free to open an issue.

## Roadmap
- [ ] Release preprocessing utilities for public chest X-ray datasets.
- [ ] Publish supervised instruction-tuning scripts and configs.
- [ ] Provide curriculum-guided reinforcement learning training pipeline.
- [ ] Add evaluation benchmarks and leaderboard submission templates.
- [ ] Share radiologist-in-the-loop annotation tools.

## Community & Support
Questions, feature requests, or bug reports can be submitted through the GitHub Issues tab. For collaboration opportunities or academic inquiries, please reach out via the contact information listed on the arXiv paper.

## Star History
If you find CX-Mind useful, consider starring the project. A star history chart will be added after the initial public release.

## License
This project is released under the [Apache License 2.0](./LICENSE).

## Citation
If you use CX-Mind in your research, please cite the accompanying paper:

```bibtex
@article{li2025cx,
  title={CX-Mind: A Pioneering Multimodal Large Language Model for Interleaved Reasoning in Chest X-ray via Curriculum-Guided Reinforcement Learning},
  author={Li, Wenjie and Zhang, Yujie and Sun, Haoran and Li, Yueqi and Zhang, Fanrui and Xu, Mengzhe and Clausich, Victoria Borja and Mellin, Sade and Yang, Renhao and Wang, Chenrun and others},
  journal={arXiv preprint arXiv:2508.03733},
  year={2025}
}
```
