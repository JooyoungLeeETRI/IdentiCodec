# IdentiCodec

### Preserving Identity: A Near-Free Lunch in Ultra-Low-Rate Face Compression

Jooyoung Lee<sup>1</sup> &nbsp; Yeongwoong Kim<sup>2</sup> &nbsp; Seong-Jun Bae<sup>1</sup> &nbsp; Jungwon Kang<sup>1</sup>

<sup>1</sup>Electronics and Telecommunications Research Institute, Republic of Korea &nbsp;·&nbsp; <sup>2</sup>Kyung Hee University, Republic of Korea

**ICLR 2027** &nbsp;|&nbsp; [arXiv](https://arxiv.org/abs/2612.30169) &nbsp;|&nbsp; [OpenReview](https://openreview.net/forum?id=c5D3rJFX1i) &nbsp;|&nbsp; [Paper (PDF)](https://openreview.net/pdf?id=c5D3rJFX1i)

---

This is the **official repository** for the paper above, accepted at ICLR 2027.

Generative codecs can compress images at ultra-low bitrates, but on faces they suffer from
*identity drift*: the reconstruction looks plausible yet depicts a different person — a failure
the usual fidelity and perceptual metrics do not capture. We add a training-time identity loss,
supervised by a frozen face-recognition network, to a face codec whose decoder is a one-step
diffusion model. On real entropy-coded bitstreams this buys a large identity gain, measured by
*held-out* recognition networks, at an almost negligible cost on every other axis — a near-free
lunch.

### Coming soon

The code and the pretrained checkpoints are being prepared and **will be released here shortly**:

- inference (encode / decode with real rANS bitstreams) and the evaluation scripts
- training: identity-loss finetuning, and the resolution-agnostic (multi-resolution) variant
- pretrained checkpoints across the rate ladder, for both model families

Please watch this repository for the release. Until then, the paper and its supplementary material
are available on [OpenReview](https://openreview.net/forum?id=c5D3rJFX1i).

### Citation

```bibtex
@inproceedings{identicodec2027,
  title     = {Preserving Identity: A Near-Free Lunch in Ultra-Low-Rate Face Compression},
  author    = {Lee, Jooyoung and Kim, Yeongwoong and Bae, Seong-Jun and Kang, Jungwon},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year         = {2027},
  url          = {https://openreview.net/forum?id=c5D3rJFX1i},
  eprint       = {2612.30169},
  archivePrefix= {arXiv},
  primaryClass = {eess.IV}
}
```
