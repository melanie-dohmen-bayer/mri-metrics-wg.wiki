## Full-Reference Metrics relevant for MRI reconstruction

|  Abbrevation | Full Name | Description | Publication Link|
|--------------|-----------|-------------|-----------|
| SSIM       | Structural Similarity Index Measure | kernel-wise comparison of lumination, structure and contrast | [From Error Visibility to Structural Similarity](https://ieeexplore.ieee.org/document/1284395)|
| MS-SSIM      |Multi-Scale SSIM | SSIM on multiple scales | [Multiscale structural similarity for image quality assessment](https://ieeexplore.ieee.org/document/1292216) |
| LPIPS   | Learned Perceptual Image Patch Similarity | learned metric based on patches | [The unreasonable effectiveness of deep features as a perceptual metric](https://arxiv.org/abs/1801.03924) |
| PSNR       | Peak Signal-to-Noise Ration | normalized inverse MSE| [Scope of validity of PSNR in image/video quality assessment](https://www.bing.com/ck/a?!&&p=225f0f0434de018738cce27a2e9b3e374b7c0eacde4d3cc94eec37dbf183cc6bJmltdHM9MTczNzUwNDAwMA&ptn=3&ver=2&hsh=4&fclid=19a28ab8-3d2b-6127-01a9-9e2f3c8f6046&psq=Huynh-Thu%2c+Q.+%26+Ghanbari%2c+M.+Scope+of+validity+of+psnr+in+image%2fvideo+quality+assessment.+Electron.+Lett.+44%2c+800%e2%80%93801+734+pdf+(2008).&u=a1aHR0cHM6Ly9hcmNoaXZlLm9yZy9kb3dubG9hZC93aWtpcGVkaWEtc2Nob2xhcmx5LXNvdXJjZXMtY29ycHVzLzEwLjEwNDkuemlwLzEwLjEwNDklMjUyRmVsJTI1M0EyMDA4MDUyMi5wZGY&ntb=1) |
| L1 / MAE   | Mean Absolute Error | pixel-wise error | - |
| L2 / MSE (RMSE/NMSE)   | Mean Squared Error (Root-/Normalized) | pixel-wise error, sensitive to single high errors | [Mean squared error: Love it or leave it? A new look at Signal Fidelity Measures](https://ieeexplore.ieee.org/document/4775883)|
| MI / NMI   | (Normalized) Mutual Information | based on entropy of binned intensities | [skimage.metrics.normalized_mutual_information](https://scikit-image.org/docs/stable/api/skimage.metrics.html#skimage.metrics.normalized_mutual_information) |
| PCC | Pearson Correlation Coefficient | linear correlation measure | [skimage.measure.pearson_corr_coeff](https://scikit-image.org/docs/stable/api/skimage.measure.html#skimage.measure.pearson_corr_coeff) |
| DSC | DICE Similarity Coefficient  | task specific for segmentation | - |

## Other Full-Reference Metrics 

|  Abbrevation | Full Name | Description | Publication Link|
|--------------|-----------|-------------|-----------|
| Downstream Dosimetry Task       | - | task specific for MRI to CT translation | - |
| CW-SSIM      | Complex Wavelet SSIM | - | - |
| DISTS   | Deep Image Structure and Texture Similarity | learned, similar to LPIPS adding texture features | [Image Quality Assessment: Unifying Structure and Texture Similarity](https://arxiv.org/abs/2004.07728) |
| AHIQ | Attention-based Hybrid Image Quality  | - | [Attentions Help CNNs See Better: Attention-based Hybrid Image Quality Assessment Network](https://ieeexplore.ieee.org/document/9857006) |
| HaarPSI | Haar wavelet-based perceptual similarity index  | - | [A Haar wavelet-based perceptual similarity index for image quality assessment](https://www.math.uni-bremen.de/cda/HaarPSI/publications/[HaarPSI_preprint_v4.pdf](https://www.math.uni-bremen.de/cda/HaarPSI/publications/HaarPSI_preprint_v4.pdf)) |




## Non-Reference Metrics
|  Abbrevation | Full Name | Description | Publication Link|
|--------------|-----------|-------------|-----------|
| BE  | blur Effect | from skimage package | - |
| BEW  | blurred edge widths | - | - |
| NIQE  | - | - | - |
| BRISQUE  | - | - | - |

