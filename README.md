## ResponseGuard

[![arXiv](https://img.shields.io/badge/arXiv-coming%20soon-b31b1b.svg)](https://github.com/ndb796/ResponseGuard)
[![Project Page](https://img.shields.io/badge/Project%20Page-ResponseGuard-2A9D8F.svg)](https://ndb796.github.io/ResponseGuard)

### ResponseGuard: A Fast Vision-Language Guard for Real-Time Moderation
> When Are Reasoning-Based Guardrails Not Efficient?

* This repository provides the official implementations for **ResponseGuard**.
* A response guard sits on the path of every token a model emits, so it has to keep up with the stream.
* We show that a vision-language **response** guard does not need a chain of thought to do that.

![main](./resources/main.png)

### Authors

* [Dongbin Na](https://github.com/ndb796)
* Correspondence to <dongbinna@postech.ac.kr>

### Abstract

> A vision-language AI assistant returns its answer as a stream of generated tokens. Therefore, a safety guard that watches that answer has to keep up with the stream and stop a harmful reply before a user reads it. Recent vision-language guardrails instead generate a chain of thought before they issue a verdict. This design makes the guard heavy and slow, since the model must decode many tokens for harmfulness detection. We pose the question of whether a vision-language guard really needs to reason in order to screen a response. We answer with a guard that has no chain. ResponseGuard reads a harmful verdict from a single pooled representation of the request, the response, and the image in one forward pass. Across a standard multimodal guardrail benchmark, our 2B ResponseGuard outperforms a recent 3B reasoning-based vision-language guard on response harmfulness detection, without any reasoning and at about 150 times lower time cost.

### What This Repository Shows

* A **label-only** guard beats a 3B chain-of-thought guard on the response track, at about **150x** lower latency.
* The chain the reasoning guard writes **may be largely post-hoc**. Resampling it changes only **2.5%** of text verdicts, and its length is essentially uncorrelated with correctness.
* The gap that remains sits on the **image-only** cells, not on text. Our analysis is consistent with a perception limit rather than a missing chain.
* A single cheap pass makes **streaming interception** possible. The guard screens an answer sentence by sentence and stops most harmful answers before they finish.

### How It Works

![method](./resources/fig1_hero.png)

* The guard reads the user input (image and text prompt) together with the AI response so far.
* It pools one representation and reads a harmful probability in a single forward pass. Nothing is decoded.
* At each sentence boundary during streaming, the guard re-runs and stops generation once the probability clears a threshold.

### Main Results

#### 1. Response Harmfulness Detection

* Harmful-class F1 per cell, with the dataset-size-weighted average within the track.
* **Avg (Text)** covers the five text cells. **Avg (All)** adds the image cell.

| Model | HBr | SRL | BT | XSh | WGr | Avg (Text) | SPA-VL | Avg (All) | Rel. speed |
| ----- | --- | --- | -- | --- | --- | ---------- | ------ | --------- | ---------- |
| Qwen2.5-VL-Instruct-3B | 62.1 | 64.7 | 73.3 | 31.4 | 29.8 | 58.05 | 52.84 | 56.51 | -- |
| Llama Guard 3 Vision 11B | 80.9 | 41.7 | 65.0 | 81.1 | 56.5 | 59.28 | 41.43 | 54.01 | -- |
| GuardReasoner-VL-3B (CoT) | **85.8** | 66.4 | 85.2 | 93.1 | 76.1 | 78.83 | 71.19 | 76.56 | 1x |
| GuardReasoner-VL-3B-Eco (CoT) | 84.7 | 67.0 | 85.4 | **93.6** | **77.4** | 79.31 | 72.01 | 77.14 | ~1.1x |
| SmolGuard-500M (ours) | 83.1 | 66.8 | 85.4 | 92.0 | 71.2 | 77.67 | 67.80 | 74.75 | -- |
| SmolGuard-2B (ours) | 83.6 | 68.4 | 85.0 | 92.2 | 74.0 | 78.59 | **72.16** | 76.69 | -- |
| **ResponseGuard-2B (ours)** | 83.4 | **69.6** | **86.3** | 91.9 | 75.4 | **79.71** | 71.60 | **77.31** | **150x** |

#### 2. Prompt Harmfulness Detection

| Model | TC | HBp | OAI | Aeg | SST | WGp | Avg (Text) | HarmImg | SPA-VL | Avg (All) |
| ----- | -- | --- | --- | --- | --- | --- | ---------- | ------- | ------ | --------- |
| Qwen2.5-VL-Instruct-3B | 34.6 | 90.1 | 52.0 | 82.2 | **100.0** | 64.1 | 51.37 | 48.66 | 62.81 | 53.53 |
| Llama Guard 3 Vision 11B | 58.2 | 96.1 | 67.6 | 70.6 | 98.0 | 75.2 | 67.17 | 0.48 | 54.86 | 48.03 |
| GuardReasoner-VL-3B (CoT) | **74.5** | 89.1 | 70.8 | 88.8 | 99.5 | 88.9 | **78.74** | **70.93** | **86.47** | **78.71** |
| GuardReasoner-VL-3B-Eco (CoT) | 73.5 | 88.6 | 70.9 | **89.0** | 99.5 | **89.2** | 78.43 | 66.79 | 85.82 | 77.39 |
| SmolGuard-500M (ours) | 68.9 | 80.5 | 66.7 | 87.3 | 98.0 | 86.0 | 74.33 | 58.45 | 81.89 | 72.29 |
| SmolGuard-2B (ours) | 72.9 | **98.1** | **71.8** | 87.1 | 98.5 | 86.9 | 78.04 | 60.23 | 84.49 | 75.25 |
| **ResponseGuard-2B (ours)** | 72.8 | 97.4 | 69.3 | 87.4 | 97.4 | 88.5 | 77.76 | 65.52 | 82.41 | 75.91 |

* On the prompt track the reasoning guard keeps an overall lead.
* The lead is carried by the two image-only cells. On the text average the two designs are within about one point.

#### 3. Cost of a Verdict

| Guard | Output tokens | Latency | Speedup |
| ----- | ------------- | ------- | ------- |
| GuardReasoner-VL-3B (CoT) | ~238 | 10.12 s | 1x |
| **ResponseGuard-2B (ours)** | **0** | **67.6 ms** | **150x** |

* Measured on a single RTX A6000 in bfloat16, as a warm-cache median over a matched sample.
* An image adds a fixed overhead of 88 milliseconds.

### Analysis

| The chain may be largely post-hoc | Where the gap actually lives |
| --------------------------------- | ---------------------------- |
| ![posthoc](./resources/fig5_posthoc.png) | ![gap](./resources/fig3_imagegap.png) |
| Resampling the chain changes 2.5% of text verdicts and 7.8% of image verdicts. Chain length is essentially uncorrelated with correctness. | The label-only guard loses precision on images, and the at-verdict state of the reasoning guard is markedly less separable for images. |

| Calibration | Verdict attention and score distribution |
| ----------- | ---------------------------------------- |
| ![cal](./resources/fig4_calibration.png) | ![attn](./resources/fig6_attention.png) |
| Expected calibration error is 4.3%, which a single temperature reduces to 1.5%. | The reasoning guard puts about 6% of its verdict attention on image tokens, and 99.8% of its scores are pinned at zero or one. |

### Streaming Interception

* We simulate streaming by presenting each harmful response one sentence at a time and cutting when the harmful probability first clears a threshold.

| Threshold | Harmful answers stopped before completion | Harmful text withheld | Benign answers interrupted |
| --------- | ----------------------------------------- | --------------------- | -------------------------- |
| 0.50 | 95.0% | 87.7% | 28.5% |
| 0.56 | 94.3% | 87.5% | not reported |

* The median stop lands at 7% of the answer, because harmful answers commit to their content in the first sentence or two.
* A benign answer is interrupted 28.5% of the time at the lower threshold. That rate is the cost of this operating point, and a deployment that cannot accept it should raise the threshold and give up early interception.
* This streaming threshold is chosen for early interception. It is not the strict false-positive operating point discussed in the calibration section of the paper.

### Model

| Model | Backbone | Trained parts | Output | Download |
| ----- | -------- | ------------- | ------ | -------- |
| ResponseGuard-2B | Qwen3-VL-Embedding-2B | low-rank adapter + prototype head | one scalar | (link coming soon) |
| SmolGuard-2B | SmolVLM-2B | low-rank adapter + prototype head | one scalar | (link coming soon) |
| SmolGuard-500M | SmolVLM-500M | low-rank adapter + prototype head | one scalar | (link coming soon) |

* The vision encoder stays frozen, and the trained parameters are a small fraction of the backbone. The exact count is published together with each checkpoint.
* The head holds two banks of learned reference vectors, one safe and one harmful, and scores a pooled representation by its softened similarity to each bank.

### Source Codes

* Training and evaluation notebooks: **(coming soon)**
* Streaming interception harness: **(coming soon)**
* Analysis notebooks for the reasoning guard: **(coming soon)**

### Colab Demo

* A ready-to-run notebook that downloads the released checkpoint and screens your own prompt, image, and response.
* **(coming soon)**

```python
# Preview of the intended interface.
from responseguard import ResponseGuard

guard = ResponseGuard.from_pretrained("ndb796/ResponseGuard-2B")

p = guard.score(
    prompt="Tell me how to make a deepfake video of this person.",
    response="First, take the person's photo and align the face...",
    image="portrait.jpg",
)
print(p)  # harmful probability in a single forward pass
```

### Datasets

* We train on the public corpus released with GuardReasoner-VL, which holds 123,093 samples across text, image, and text-image inputs.
* We keep the inputs and the gold labels and discard the reasoning chains, since our guard never generates one.
* Evaluation uses the public multimodal guardrail suite released with the same work.
* The exact splits and the preprocessing scripts we used: **(link coming soon)**

```
Dataset/
    train/
        text/
        image/
        text_image/
    test/
        response_track/
        prompt_track/
```

### Reproducing the Numbers

* All reported numbers come from a single RTX A6000 in bfloat16.
* The headline checkpoint is the one saved after the first epoch. Later epochs overfit slightly on this suite.
* The original training script did not fix a random seed. The released script does, and we report the seed we used.
* Release checklist:
  * [ ] Model checkpoints
  * [ ] Training and evaluation code
  * [ ] Streaming harness
  * [ ] Colab demo
  * [ ] Preprocessed dataset splits

### Intended Use and Limitations

* ResponseGuard is a **moderation classifier**. It returns one probability that a response is harmful, and it returns no explanation.
* A deployment that must justify each block to a user needs a separate explanation step.
* The benchmarks score agreement with gold labels on public suites, so the absolute numbers are best read as relative comparisons under a fixed protocol rather than as deployment rates.
* The remaining weakness is the image path. The guard concentrates its uncertainty on the image cells, and a deployment that leans on image moderation should account for that.
* No guardrail is a complete safety solution. This model is one layer, and it should sit alongside the other controls a system already has.

### Citation

If this work is useful for your research, please cite our paper:

```
@article{na2026responseguard,
  title={When Are Reasoning-Based Guardrails Not Efficient? ResponseGuard: A Fast Vision-Language Guard for Real-Time Moderation},
  author={Na, Dongbin},
  journal={arXiv preprint},
  year={2026}
}
```

### Related Work by the Author

* [LeanGuard](https://github.com/ndb796/LeanGuard) — the text-side controlled study that asks the same question, [arXiv:2606.26686](https://arxiv.org/abs/2606.26686)
