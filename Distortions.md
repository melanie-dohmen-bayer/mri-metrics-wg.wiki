Please add any kind of distortions / quality deficiencies / artifacts, that typically appear during MR reconstruction.

| short name | where and why it appears | possible simulation/ implementation; parameters |
|------------|------------------------- |--------------------------------------|
| Noise addition | noise on each single coil | [pseudo-replica method](https://eur03.safelinks.protection.outlook.com/?url=https%3A%2F%2Fonlinelibrary.wiley.com%2Fdoi%2F10.1002%2Fmrm.21728&data=05%7C02%7C%7Caf243c06a9b14a5ea5cd08dd4d02b6b1%7Cfcb2b37b5da0466b9b830014b67a7c78%7C0%7C0%7C638751396279518475%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=CmxpJHwrPFBWBSGgRWs3hlwRpEtgRaFkJKgsQlubDQ4%3D&reserved=0))|
| Aliasing artifacts | Depend on undersampling pattern and k-space trajectory | e.g. 1D from 2D undersampling/ 2D from 3D undersampling|
| Spatial Blur     | when reconstructed images are optimized with error metrics, such as MAE or MSE | upsampling, convolution with Gaussian Filter, downsampling; $\sigma$  |
| Inter-scan misalignment | For joint reconstruction algorithms, displacement between separate contrast images | |
| Motion Blur | motion of patient during acquisition | |
| Field Bias | non-uniform magnetic field across patient | multiplication with simulated bias fiels? |
| Geometric Distortions | source? | |
| Wavelet compression | only relevant for certain types of reconstruction algorithms | |
| Spatially windowed artifacts | Above distortions being applied only locally | |
