## Full-Reference Metrics relevant for MRI reconstruction

|  Abbrevation | Full Name | Description | Publication Link|
|--------------|-----------|-------------|-----------|
| SSIM       | Structural Similarity Index Measure | kernel-wise comparison of lumination, structure and contrast | [From Error Visibility to Structural Similarity](https://ieeexplore.ieee.org/document/1284395)|
| MS-SSIM      |Multi-Scale SSIM | SSIM on multiple scales | [Multiscale structural similarity for image quality assessment](https://ieeexplore.ieee.org/document/1292216) |
| LPIPS   | Learned Perceptual Image Patch Similarity | learned metric based on patches | [The unreasonable effectiveness of deep features as a perceptual metric](https://arxiv.org/abs/1801.03924) |
| FID   | Frechet Inception Distance | learned metric based on mean/covariance statistics of high-level features | [GANs Trained by a Two Time-Scale Update Rule Converge to a Local Nash Equilibrium](https://arxiv.org/abs/1706.08500) |
| PSNR       | Peak Signal-to-Noise Ration | normalized inverse MSE| [Scope of validity of PSNR in image/video quality assessment](https://www.bing.com/ck/a?!&&p=225f0f0434de018738cce27a2e9b3e374b7c0eacde4d3cc94eec37dbf183cc6bJmltdHM9MTczNzUwNDAwMA&ptn=3&ver=2&hsh=4&fclid=19a28ab8-3d2b-6127-01a9-9e2f3c8f6046&psq=Huynh-Thu%2c+Q.+%26+Ghanbari%2c+M.+Scope+of+validity+of+psnr+in+image%2fvideo+quality+assessment.+Electron.+Lett.+44%2c+800%e2%80%93801+734+pdf+(2008).&u=a1aHR0cHM6Ly9hcmNoaXZlLm9yZy9kb3dubG9hZC93aWtpcGVkaWEtc2Nob2xhcmx5LXNvdXJjZXMtY29ycHVzLzEwLjEwNDkuemlwLzEwLjEwNDklMjUyRmVsJTI1M0EyMDA4MDUyMi5wZGY&ntb=1) |
| L1 / MAE   | Mean Absolute Error | pixel-wise error | - |
| L2 / MSE (RMSE/NMSE)   | Mean Squared Error (Root-/Normalized) | pixel-wise error, sensitive to single high errors | [Mean squared error: Love it or leave it? A new look at Signal Fidelity Measures](https://ieeexplore.ieee.org/document/4775883)|
| MI / NMI   | (Normalized) Mutual Information | based on entropy of binned intensities | [skimage.metrics.normalized_mutual_information](https://scikit-image.org/docs/stable/api/skimage.metrics.html#skimage.metrics.normalized_mutual_information) |
| PCC | Pearson Correlation Coefficient | linear correlation measure | [skimage.measure.pearson_corr_coeff](https://scikit-image.org/docs/stable/api/skimage.measure.html#skimage.measure.pearson_corr_coeff) |
| DSC | DICE Similarity Coefficient  | task specific for segmentation | - |

## Other Full-Reference Metrics 

|  Abbrevation | Full Name | Description | Publication Link|
|--------------|-----------|-------------|-----------|
| Dosimetric       | - | task specific for MRI-only radiation therapy: compares the radiation dosage plan based off the synthetic CT to that which the patient received based on the true CT | [Machine Learning for Medical Image Translation: A Systematic Review](https://www.mdpi.com/2306-5354/10/9/1078) |
| CW-SSIM      | Complex Wavelet SSIM | more robust to small translations + rotations | [Complex Wavelet Structural Similarity: A New Image Similarity Index](https://ieeexplore.ieee.org/document/5109651) |
| DISTS   | Deep Image Structure and Texture Similarity | learned, similar to LPIPS adding texture features | [Image Quality Assessment: Unifying Structure and Texture Similarity](https://arxiv.org/abs/2004.07728) |
| DFD  | Deep Feature Distance | learned, similarity of network-extracted latent representations | [Using deep feature distances for evaluating the perceptual quality of MR image reconstructions](https://github.com/StanfordMIMI/deep-feature-mr-recon) |
| AHIQ | Attention-based Hybrid Image Quality  | Learned metric, won the [NTIRE Challange 2022](https://openaccess.thecvf.com/content/CVPR2022W/NTIRE/papers/Gu_NTIRE_2022_Challenge_on_Perceptual_Image_Quality_Assessment_CVPRW_2022_paper.pdf) | [Attentions Help CNNs See Better: Attention-based Hybrid Image Quality Assessment Network](https://ieeexplore.ieee.org/document/9857006) |
| VIF | Visual information fidelity  | Haar Wavelet Based Quality Metric | [Low-complexity computation of visual information fidelity in the discrete wavelet domain](https://ieeexplore.ieee.org/document/5496298) |
| HaarPSI | Haar wavelet-based perceptual similarity index  | Best performing on medical images in this [paper](https://arxiv.org/abs/2203.07809) | [A Haar wavelet-based perceptual similarity index for image quality assessment](https://www.math.uni-bremen.de/cda/HaarPSI/publications/[HaarPSI_preprint_v4.pdf](https://www.math.uni-bremen.de/cda/HaarPSI/publications/HaarPSI_preprint_v4.pdf)) |

## Non-Reference Metrics
|  Abbrevation | Full Name | Description | Publication Link|
|--------------|-----------|-------------|-----------|
| BE  | blur Effect | compares difference between original and blurred image version | [skimage.measure.blur_effect](https://scikit-image.org/docs/stable/api/skimage.measure.html#skimage.measure.blur_effect) |
| BEW  | blurred edge widths | detect edges and measure width with intensity gradient  | [A no-reference perceptual blur metric](https://ieeexplore.ieee.org/document/1038902) |
| NIQE  | Natural Image Quality Evaluator | learns model for natural images, calculates deviation to this model | [Making a “Completely Blind” Image Quality Analyzer](https://ieeexplore.ieee.org/document/6353522) |
| BRISQUE  | Blind/Referenceless Image Spatial Quality Evaluator | learn pixel-based neighborhood features of distorted and normal images | [Blind/Referenceless Image Spatial Quality Evaluator](https://ieeexplore.ieee.org/document/6190099) |
| HyS-net  | Blind/Referenceless Image Quality Evaluator | learn content-adaptive hypernetwork for quality prediction  | [Blind Image Quality Assessment for MRI with A Deep Three-dimensional content-adaptive Hyper-Network](https://arxiv.org/abs/2107.06888) |
| QEMDIM | No Reference IQA | uses multi-directional filters to extract quality-aware features | [Quality evaluation of no-reference MR images using multidirectional filters and image statistics](https://doi.org/10.1002/mrm.27084) |
| NOMRIQA | No Reference IQA | uses high-boost filtering of binary coefficients | [No-reference image quality assessment of magnetic resonance images with high-boost filtering and local features](https://doi.org/10.1002/mrm.28201) |

## Which metrics are used most frequently?

![image](https://github.com/user-attachments/assets/aa2fa950-e0da-4231-a600-51856393919d)
Fig.4b from Y. Chen et al., "AI-Based Reconstruction for Fast MRI—A Systematic Review and Meta-Analysis," in Proceedings of the IEEE, vol. 110, no. 2, pp. 224-245, Feb. 2022, doi: 10.1109/JPROC.2022.3141367. 

![image](https://github.com/user-attachments/assets/eb3b46ce-66f2-4ed9-a0dd-f3eb2312f1fd)
Fig.9a from Safari M, Eidex Z, Chang CW, Qiu RLJ, Yang X. Advancing MRI Reconstruction: A Systematic Review of Deep Learning and Compressed Sensing Integration. ArXiv [Preprint]. 2025 Feb 1:arXiv:2501.14158v2. PMID: 39975448; PMCID: PMC11838702.
