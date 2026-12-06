Response to Comment

1.-The novelty is moderate, as the proposed modules extend existing anatomical guidance and conditional diffusion strategies (like Chen et al. ECCV 2022, "Simple Baselines for Image Restoration" not cited). 
EDiffSR, a baseline, already uses simple gates and a conditional prior module. Please state clearly what is new beyond them.
**Response to ComThank you for this insightful comment. We agree that the original manuscript did not sufficiently distinguish our contributions from existing gated feature interaction and conditional diffusion approaches. We have therefore revised the Related Work and Methodology sections to clarify the methodological differences and acknowledge the relevant prior studies.

Specifically, Chen et al. introduced NAFNet, demonstrating the effectiveness of activation-free feature processing and simple multiplicative gating for general image restoration. EDiffSR further incorporated simple gating, timestep-dependent affine modulation in its 
Efficient Activation Blocks (EABs), and a Conditional Prior Enhancement Module (CPEM) for remote sensing image super-resolution. We acknowledge these important contributions and do not claim that simple gating, NAF-style blocks, or timestep modulation are novel in isolation.

The novelty of ACP-DiffSR lies instead in the coordinated design of three complementary mechanisms for anatomical structure preservation in MRI super-resolution:

HFSP explicitly constructs high-frequency structural prompts by exploiting residual and spatial-gradient information, providing anatomy-oriented guidance rather than relying solely on generic LR-derived conditional features.

GCI introduces timestep-conditioned cross-branch interaction to regulate the injection strength of anatomical guidance into diffusion features. Unlike conventional intra-block multiplicative gating, it explicitly controls the contribution of the anatomical prior throughout reverse diffusion.

TANAF adapts intermediate denoising feature transformations to diffusion stages and works jointly with GCI, separating internal feature adaptation from external anatomical-prior injection.

To substantiate these contributions, we have added component-wise ablation experiments, four GCI fusion variants, timestep sensitivity analysis, and gate activation curves. These results demonstrate the complementary roles of the proposed mechanisms.

We have also moderated our novelty claims to emphasize the MRI-oriented integration and coordinated operation of these components rather than claiming individual gating or modulation operations as entirely new.


2.-The authors should clarify whether dataset splitting was performed at the patient level to prevent potential data leakage.
**Response to Comment 2:**
Thank you for raising this important concern. We confirm that the IXI-T1 dataset was partitioned at the subject level before 2D slice extraction to prevent potential data leakage.

Specifically, the 581 T1-weighted MRI volumes were randomly divided into training, validation, and testing subsets using a ratio of 6:2:2, corresponding to 349, 116, and 116 subjects, respectively. 
Only after this subject-level partitioning were axial 2D slices extracted independently from each subset, resulting in 89,539 training slices, 22,835 validation slices, and 22,835 testing slices.

Therefore, slices originating from the same subject cannot appear across different subsets, ensuring subject-level independence between training, validation, and testing data. The held-out test subjects were not used for model training, parameter optimization, or model selection.

We have revised the Dataset Description and Experimental Settings sections to explicitly clarify the subject-level splitting procedure and the order of data preprocessing and slice extraction.


3，-The best IXI T1 ×2 PSNR (27.62 dB) is below what bicubic interpolation typically reaches on IXI in other studies (more than 30 dB). Please report a bicubic baseline and fully describe the intensity normalization, slice selection and PSNR computation.
**Response to Comment 3:**
Thank you for this valuable suggestion. We agree that comparisons with closely related methods and a clearer description of their input conditions are important for establishing the effectiveness of ACP-DiffSR.

In the revised manuscript, we have expanded the Related Work section to discuss Eg-Diff and existing high-frequency-guided diffusion methods for MRI super-resolution, highlighting their respective conditioning strategies and differences from our framework. 
We have also clarified the distinction between single-contrast and multi-contrast MRI reconstruction. In particular, ACP-DiffSR operates on single-contrast T1-weighted MRI, whereas methods using additional MRI contrasts have different input conditions. 
Therefore, their reported quantitative results are not directly compared with ours.

Furthermore, we introduced a Bicubic interpolation baseline for ×2 super-resolution on the IXI-T1 dataset. Using 1,000 matched LR-HR test pairs, Bicubic achieved a PSNR of 26.27 ± 3.70 dB, an SSIM of 0.83 ± 0.08, an RMSE of 0.0526 ± 0.0196, 
and an HFEN of 0.2141 ± 0.0443. This additional experiment provides a conventional interpolation reference for assessing reconstruction performance.


4.-Name and cite the brain tumor dataset (BraTS?)
Minor: The baselines VDSR, Meta-SR, BI-DiffSR and EDiffSR should be cited.
**Response to Comment 4:**
Thank you for pointing out these omissions. We have revised the manuscript to clarify the dataset source and complete the missing references.

Regarding the brain tumor dataset, we clarify that our experiments did not use the BraTS dataset. Instead, we used the publicly available Brain Tumor MRI Dataset provided by Masoud Nickparvar on Kaggle. 
This dataset contains 7,200 2D brain MRI images across four categories: glioma, meningioma, pituitary tumor, and no tumor. It provides predefined training and testing subsets containing 5,600 and 1,600 images, respectively. 
We have corrected the dataset name, description, and citation in the revised manuscript to avoid confusion with BraTS.

In addition, we have added the missing references for all four baseline methods: VDSR, Meta-SR, BI-DiffSR, and EDiffSR. Their citations have been incorporated into the Related Work section and the corresponding quantitative comparison tables.

These revisions improve the accuracy of dataset identification and ensure that all compared methods are appropriately acknowledged.
