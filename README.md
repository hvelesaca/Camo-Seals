# Camo-Seals: A Cross-Spectral Benchmark Dataset for Camouflaged Seal Detection in Arctic Aerial Imagery
This paper introduces Camo-Seals, a new benchmark dataset for cross-spectral camouflaged seal detection built from co-registered visible–thermal aerial image pairs acquired during Arctic wildlife surveys. To ensure a standardized and comprehensive evaluation, five widely recognized camouflaged object detection (COD) metrics are adopted, encompassing structural similarity, boundary accuracy, and global alignment. Fifteen state-of-the-art COD architectures are benchmarked across RGB, thermal, and fused cross-spectral inputs, covering a broad range of CNN-based, transformer-based, and multimodal designs. Results demonstrate that cross-spectral fusion consistently outperforms unimodal inference, with SWNet and AVNet achieving the best overall performance when combining RGB and thermal modalities, surpassing all single-modality baselines by up to 13% in weighted F-measure. The Camo-Seals dataset is publicly released to foster research at the intersection of computer vision, cross-spectral fusion, and ecological monitoring of camouflaged Arctic wildlife.

DOI: https://doi.org/10.1016/j.ecoinf.2026.104190

### Repositories and results

| Category | Technique | Repository | Optimizer | LR | BS | Epochs | Scheduler |
|---|---|---|---|---:|---:|---:|---|
| AD-based | DRAEM | [GitHub](https://github.com/VitjanZ/DRAEM) | Adam | 1e-3 | 8 | 700 | MultiStepLR |
| AD-based | MMR | [GitHub](https://github.com/zhangzilongc/MMR) | AdamW | 5e-2 | 64 | 200 | — |
| AD-based | MemSeg | [GitHub](https://github.com/TooTouch/MemSeg) | AdamW | 3e-2 | 8 | 1000 | CosineAnnealingWR |
| AD-based | CLIP | [GitHub](https://github.com/maticFuc/AnomalyVFM) | — | — | — | — | — |
| AD-based | DINOv2 | [GitHub](https://github.com/maticFuc/AnomalyVFM) | — | — | — | — | — |
| AD-based | DINOv3 | [GitHub](https://github.com/maticFuc/AnomalyVFM) | — | — | — | — | — |
| AD-based | RADIO | [GitHub](https://github.com/maticFuc/AnomalyVFM) | — | — | — | — | — |
| AD-based | SigLIP2 | [GitHub](https://github.com/maticFuc/AnomalyVFM) | — | — | — | — | — |
| COD-based | BASNet | [GitHub](https://github.com/xuebinqin/BASNet) | Adam | 1e-3 | 8 | 1000 | ReduceLROnPlateau |
| COD-based | SINet-v2 | [GitHub](https://github.com/GewelsJI/SINet-V2) | Adam | 1e-4 | 16 | 150 | Custom (Adjust LR) |
| COD-based | BGNet | [GitHub](https://github.com/thograce/BGNet) | Adam | 1e-4 | 12 | 100 | Custom (Poly LR) |
| COD-based | OCENet | [GitHub](https://github.com/Carlisle-Liu/OCENet) | Adam | 1e-5 | 4 | 50 | StepLR |
| COD-based | DGNet | [GitHub](https://github.com/gewelsji/dgnet) | AdamW | 5e-5 | 16 | 150 | CosineAnnealingLR |
| COD-based | HitNet | [GitHub](https://github.com/HUuxiaobin/HitNet) | AdamW | 1e-4 | 8 | 150 | Custom (Adjust LR) |
| COD-based | PCNet | [GitHub](https://github.com/yjybuaa/PlantCamo) | AdamW | 1e-4 | 8 | 150 | Custom (Adjust LR) |
| COD-based | CTF-Net | [GitHub](https://github.com/zcc0616/CTF-Net) | Adam | 1e-4 | 12 | 100 | Custom (Poly LR) |
| COD-based | ARNet | [GitHub](https://github.com/akuan1234/ARNet) | Adam | 5e-5 | 16 | 150 | Adjust LR |
| COD-based | CHNet | [GitHub](https://github.com/akuan1234/CHNet) | Adam | 5e-5 | 24 | 180 | Adjust LR |
| COD-based | ARNet-v2 | [GitHub](https://github.com/akuan1234/ARNet-v2) |Adam | 5e-5 | 8 | 200 | Adjust LR |
| COD-based | AINet | [GitHub](https://github.com/hvelesaca/AINet) | AdamW | 1e-4 | 16 | 150 | CosineAnnealingLR |


## Citation
If you use this paper, please cite us, 
```
@article{velesaca2026camo-seals,
  title = {Camo-Seals: A cross-spectral benchmark dataset for camouflaged seal detection in arctic aerial imagery},
  author = {Henry O. Velesaca and Luigi Miranda and Andrea Mero and Ana María Jalca Montaño and Angel D. Sappa}
  journal = {Ecological Informatics},
  pages = {104190},
  year = {2026},
  issn  = {1574-9541},
  doi  = {https://doi.org/10.1016/j.ecoinf.2026.104190}
}
```

Please also acknowledge and cite the article,
```
@misc{noaArcticSeals2021,
  author       = {{Alaska Fisheries Science Center}},
  title        = {A Dataset for Machine Learning Algorithm Development},
  year         = {2021},
  howpublished = {NOAA Fisheries InPort; distributed by LILA BC},
  url          = {https://www.fisheries.noaa.gov/inport/item/63322},
  note         = {Released under the Community Data License Agreement (permissive variant). \url{https://lila.science/datasets/noaa-arctic-seals-2019/}, Accessed: 2026-10-16}
}
```
