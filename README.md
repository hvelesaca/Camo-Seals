# Camo-Seals: A Cross-Spectral Benchmark Dataset for Camouflaged Seal Detection in Arctic Aerial Imagery
This paper introduces Camo-Seals, a new benchmark dataset for cross-spectral camouflaged seal detection built from co-registered visible–thermal aerial image pairs acquired during Arctic wildlife surveys. To ensure a standardized and comprehensive evaluation, five widely recognized camouflaged object detection (COD) metrics are adopted, encompassing structural similarity, boundary accuracy, and global alignment. Fifteen state-of-the-art COD architectures are benchmarked across RGB, thermal, and fused cross-spectral inputs, covering a broad range of CNN-based, transformer-based, and multimodal designs. Results demonstrate that cross-spectral fusion consistently outperforms unimodal inference, with SWNet and AVNet achieving the best overall performance when combining RGB and thermal modalities, surpassing all single-modality baselines by up to 13% in weighted F-measure. The Camo-Seals dataset is publicly released to foster research at the intersection of computer vision, cross-spectral fusion, and ecological monitoring of camouflaged Arctic wildlife.

DOI: https://doi.org/10.1016/j.ecoinf.2026.104190

### Repositories and results
| Technique | Repository | Results |
| :--- | :--- | :--- |
| BASNet | https://github.com/xuebinqin/BASNet | [RGB](./results/BASNet_Seals_RGB) \| [Thermal](./results/BASNet_Seals_Thermal) |
| SINet-v2 | https://github.com/GewelsJI/SINet-V2 | [RGB](./results/SINet-v2_Seals_RGB) \| [Thermal](./results/SINet-v2_Seals_Thermal) |
| C²F-Net | https://github.com/thograce/C2FNet | [RGB](./results/C2FNet_Seals_RGB) \| [Thermal](./results/C2FNet_Seals_Thermal) |
| BGNet | https://github.com/thograce/BGNet | [RGB](./results/BGNet_Seals_RGB) \| [Thermal](./results/BGNet_Seals_Thermal) |
| OCENet | https://github.com/Carlisle-Liu/OCENet | [RGB](./results/OCENet_Seals_RGB) \| [Thermal](./results/OCENet_Seals_Thermal) |
| DGNet | https://github.com/gewelsji/dgnet | [RGB](./results/DGNet_Seals_RGB) \| [Thermal](./results/DGNet_Seals_Thermal) |
| HitNet | https://github.com/HUuxiaobin/HitNet | [RGB](./results/Hitnet_Seals_RGB) \| [Thermal](./results/Hitnet_Seals_Thermal) |
| ARNet | https://github.com/akuan1234/ARNet | [RGB](./results/ARNet_Seals_RGB) \| [Thermal](./results/ARNet_Seals_Thermal) |
| ARNet-v2 | https://github.com/akuan1234/ARNet-v2 | [RGB](./results/ARNet-v2_Seals_RGB) \| [Thermal](./results/ARNet-v2_Seals_Thermal) |
| CHNet | https://github.com/akuan1234/CHNet | [RGB](./results/CHNet_Seals_RGB) \| [Thermal](./results/CHNet_Seals_Thermal) |
| CTF-Net | https://github.com/zcc0616/CTF-Net | [RGB](./results/CTF-Net_Seals_RGB) \| [Thermal](./results/CTF-Net_Seals_Thermal) |
| PCNet | https://github.com/yjybuaa/PlantCamo | [RGB](./results/PCNet_Seals_RGB) \| [Thermal](./results/PCNet_Seals_Thermal) |
| SegDINO | https://github.com/script-Yang/SegDINO | [RGB](./results/SegDINO_Seals_RGB) \| [Thermal](./results/SegDINO_Seals_Thermal) |
| AINet | https://github.com/hvelesaca/AINet | [RGB](./results/AINet_Seals_RGB) \| [Thermal](./results/AINet_Seals_Thermal) |
| SAM2-UNet | https://github.com/WZH0120/SAM2-UNet | [RGB](./results/SAM2-UNet_Seals_RGB) \| [Thermal](./results/SAM2-UNet_Seals_Thermal) |
| RTFNet | https://github.com/yuxiangsun/RTFNet | [RGB](./results/RTFNet_Seals_RGB) \| [Thermal](./results/RTFNet_Seals_Thermal) \| [RGB + Thermal](./results/RTFNet_Seals_RGB_Thermal) |
| FEANet | https://github.com/matrixgame2018/FEANet | [RGB](./results/FEANet_Seals_RGB) \| [Thermal](./results/FEANet_Seals_Thermal) \| [RGB + Thermal](./results/FEANet_Seals_RGB_Thermal) |
| TDFusion | https://github.com/HaowenBai/TDFusion | [RGB](./results/TDFusion_Seals_RGB) \| [Thermal](./results/TDFusion_Seals_Thermal) \| [RGB + Thermal](./results/TDFusion_Seals_RGB_Thermal) |
| AVNet | https://github.com/hvelesaca/AVNet | [RGB](./results/AVNet_Seals_RGB) \| [Thermal](./results/AVNet_Seals_Thermal) \| [RGB + Thermal](./results/AVNet_Seals_RGB_Thermal) |
| FCBNet | https://github.com/leoxthomas/fcbnet | [RGB](./results/FCBNet_Seals_RGB) \| [Thermal](./results/FCBNet_Seals_Thermal) \| [RGB + Thermal](./results/FCBNet_Seals_RGB_Thermal) |
| SWNet | https://github.com/hvelesaca/SWNet | [RGB](./results/SWNet_Seals_RGB) \| [Thermal](./results/SWNet_Seals_Thermal) \| [RGB + Thermal](./results/SWNet_Seals_RGB_Thermal) |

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
