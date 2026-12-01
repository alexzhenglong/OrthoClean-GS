# OrthoDyn-GS

**Observation-Reliability-Aware 3D Gaussian Splatting for UAV Orthophoto Mapping in Dynamic Urban Scenes**

Zhenglong Cai, He Huang, San Jiang, Xingchen Liu, Haoran Gao, and Junxing Yang

[![Project Page](https://img.shields.io/badge/Project-Page-blue?style=for-the-badge&logo=github)](https://alexzhenglong.github.io/OrthoClean-GS/)

## Overview

Moving vehicles occlude road surfaces and appear at different locations across overlapping UAV images. These inconsistent observations can introduce vehicle residues, duplicated textures, discontinuous road markings, and local distortions into digital orthophoto maps (DOMs).

OrthoDyn-GS models vehicle interference as a **view-dependent observation reliability** problem. It reduces the influence of vehicle-affected observations during multi-view optimization and uses unobstructed observations from overlapping images to recover the static mapping surface.

## Method

1. **Associate vehicle observations with 3D anchors.** Semantic priors identify vehicle-affected regions in UAV images. Calibrated photogrammetric projection associates these regions with spatial anchors derived from structure from motion (SfM).
2. **Optimize the Gaussian representation with observation reliability.** A learnable reliability factor reduces the influence of unreliable observations while preserving geometry and appearance from unobstructed views.
3. **Filter residual vehicle responses and render the DOM.** Dynamic filtering suppresses Gaussian primitives that retain a strong vehicle-related response. Metric orthographic Gaussian rasterization then produces the DOM.

## Evaluation

Artifact Pixel Density (APD) measures residual vehicle-related artifacts in the DOM. Structural length errors assess local metric consistency, and novel-view synthesis metrics evaluate the underlying Gaussian representation. Ablation experiments on BUCEA, Switzerland, and Dominicana Highway-1 examine the effects of reliability modulation and final dynamic filtering.

## Project resources

Visit the [project page](https://alexzhenglong.github.io/OrthoClean-GS/) for interactive visual results. The code and datasets are planned for release.

## Citation

```bibtex
@unpublished{cai_orthodyn_gs,
  title  = {{OrthoDyn-GS}: Observation-Reliability-Aware {3D} Gaussian
            Splatting for {UAV} Orthophoto Mapping in Dynamic Urban Scenes},
  author = {Cai, Zhenglong and Huang, He and Jiang, San and
            Liu, Xingchen and Gao, Haoran and Yang, Junxing},
  note   = {Manuscript}
}
```
