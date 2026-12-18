<p align="center">

  <h1 align="center">RawSLAM: Online HDR Gaussian SLAM from Linear Radiance</h1>
  <p align="center">
    <a href="https://scholar.google.com/citations?user=vg4rVmUAAAAJ&hl=es"><strong>Marina Orozco González</strong></a>
    ·
    <a href="https://scholar.google.es/citations?user=BNdMkI8AAAAJ&hl=es"><strong>Luis Merino</strong></a>
  </p>
  <p align="center"><a href="https://robotics.upo.es/">Service Robotics Lab</a> · Universidad Pablo de Olavide</p>

  <h3 align="center">3DV 2027</h3>

  <h3 align="center"><a href="https://arxiv.org/abs/2609.20589">Paper</a> | <a href="https://github.com/marinaog/RawSLAM-MonoGS">Code</a> | <a href="https://huggingface.co/datasets/marinaog00/RawSLAM">Dataset</a> | <a href="https://marinaog.github.io/RawSLAM/">Project Page</a></h3>
  <div align="center"></div>
</p>

<p align="center">
  <a href="https://marinaog.github.io/RawSLAM/">
    <img src="docs/static/videos/christmas/readme_video.webp" alt="RawSLAM: novel views of the christmas scene from the MonoGS baseline and from RawSLAM on 8-bit LDR and 16-bit HDR input, with the exposure changed after capture" width="100%">
  </a>
</p>
<p align="center">
Novel views of the <i>christmas</i> scene: the MonoGS baseline, then our pipeline trained on 8-bit LDR input (left) and on 16-bit linear HDR input (right), shown as linear radiance (top) and tonemapped (bottom).
The HDR map stores linear scene radiance, so its novel views can be re-exposed and white-balanced after capture: try it in the interactive viewer on the <a href="https://marinaog.github.io/RawSLAM/">project page</a>.
</p>
<br>

This repository is the entry point to the RawSLAM code. Every method lives in a fork of its original repository, so our changes can be read as a diff against the upstream code.

# 1. RawSLAM

<h2 align="center"><a href="https://github.com/marinaog/RawSLAM-MonoGS">marinaog/RawSLAM-MonoGS</a></h2>
<p align="center"><b>The code of our method</b></p>

```bash
git clone --recursive https://github.com/marinaog/RawSLAM-MonoGS.git
```

RawSLAM is implemented on top of [MonoGS](https://github.com/muskie82/MonoGS). Its HDR rasterizer, [RawSLAM-diff-gaussian-rasterization-w-pose](https://github.com/marinaog/RawSLAM-diff-gaussian-rasterization-w-pose), is included as a git submodule and installed with it. See the repository's README for installation and usage.

# 2. Baselines

The baselines of the paper, adapted to HDR input. Each fork points to its adapted rasterizer, so it is installed with the rest of the method.

###  SplaTAM:     [marinaog/RawSLAM-SplaTAM](https://github.com/marinaog/RawSLAM-SplaTAM)

```bash
git clone --recursive https://github.com/marinaog/RawSLAM-SplaTAM.git
```

Adapted from [SplaTAM](https://github.com/spla-tam/SplaTAM). Rasterizer: [RawSLAM-diff-gaussian-rasterization-w-depth](https://github.com/marinaog/RawSLAM-diff-gaussian-rasterization-w-depth) (git submodule).

### Gaussian SLAM: [marinaog/RawSLAM-Gaussian-SLAM](https://github.com/marinaog/RawSLAM-Gaussian-SLAM)

```bash
git clone https://github.com/marinaog/RawSLAM-Gaussian-SLAM.git
```

Adapted from [Gaussian-SLAM](https://github.com/VladimirYugay/Gaussian-SLAM). Rasterizer: [RawSLAM-gaussian_rasterizer](https://github.com/marinaog/RawSLAM-gaussian_rasterizer) (installed by `environment.yml`).

### DROID-W: [marinaog/RawSLAM-DROID-W](https://github.com/marinaog/RawSLAM-DROID-W)

```bash
git clone --recursive https://github.com/marinaog/RawSLAM-DROID-W.git
```

Adapted from [DROID-W](https://github.com/MoyangLi00/DROID-W). Rasterizer: [RawSLAM-diff-gaussian-rasterization-w-pose](https://github.com/marinaog/RawSLAM-diff-gaussian-rasterization-w-pose) (git submodule, the same one as RawSLAM).

### ORB-SLAM2: [marinaog/RawSLAM-ORB_SLAM2](https://github.com/marinaog/RawSLAM-ORB_SLAM2)

```bash
git clone https://github.com/marinaog/RawSLAM-ORB_SLAM2.git
```

Adapted from [ORB-SLAM2](https://github.com/raulmur/ORB_SLAM2).

# 3. Dataset recording

[**Record-from-RealSense**](https://github.com/marinaog/Record-from-RealSense) is the code used to record the RawSLAM dataset: it captures RAW, sRGB, depth and IMU data from Intel RealSense cameras and synchronizes them with ground-truth poses from a motion-capture system.

The dataset is available on Hugging Face in two parts: [part 1](https://huggingface.co/datasets/marinaog00/RawSLAM) and [part 2](https://huggingface.co/datasets/marinaog002/rawslam2) (*candles* scene).


# Acknowledgements

This work builds on the first author’s master’s thesis at the University of Amsterdam, supervised by Vladimir Yugay and Xiaoyan Xing, who contributed to the initial idea, guided the thesis, and provided feedback during the early stages of this work. We also thank Dr. Arnoud Visser, the Intelligent Robotics Lab and the CVLab at the University of Amsterdam for providing the equipment and facilities used for data collection.

RawSLAM builds on [MonoGS](https://github.com/muskie82/MonoGS), [SplaTAM](https://github.com/spla-tam/SplaTAM), [Gaussian-SLAM](https://github.com/VladimirYugay/Gaussian-SLAM), [DROID-W](https://github.com/MoyangLi00/DROID-W), [ORB-SLAM2](https://github.com/raulmur/ORB_SLAM2) and their rasterizers. We thank their authors for releasing their code.


# Citation

If you use RawSLAM or its dataset, please cite:

```bibtex
@inproceedings{orozco2027rawslam,
  title     = {{RawSLAM}: Online {HDR} Gaussian {SLAM} from Linear Radiance},
  author    = {Orozco Gonz{\'a}lez, Marina and Merino, Luis},
  booktitle = {International Conference on 3D Vision (3DV)},
  year      = {2027}
}
```

# License

The code in each fork keeps the license of its original repository. The RawSLAM dataset is released under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) license.

