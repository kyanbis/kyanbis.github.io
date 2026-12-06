Response to Comment

Novelty is limited, as the modules resemble standard gating, FiLM-style modulation, and timestep embedding, and the claim of dynamic adaptation across timesteps is never demonstrated. The data split is unclear (slice-level versus patient-level, with leakage risk), 
the tumor dataset is unnamed and undescribed, training details are missing. Some tables look inconsistent (PSNR versus MSE mismatches, identical RCAN MSE across scales), and the ablation is cumulative only, on one dataset, with a weak baseline that inflates the apparent gain. 
The central "anatomical prior" is not defined.

Thank you for this comprehensive assessment. We acknowledge that the original manuscript did not sufficiently explain the methodological contributions or provide adequate experimental details. We have therefore made substantial revisions to address these concerns.

1. Methodological novelty and dynamic adaptation. We have clarified that the novelty of ACP-DiffSR does not lie in independently introducing standard gating, FiLM-style modulation, or timestep embeddings. Instead, it lies in the coordinated design of three MRI-oriented mechanisms: 
HFSP explicitly extracts high-frequency residual and spatial-gradient cues; GCI regulates the injection of anatomical guidance into diffusion features according to the current timestep; and TANAF adapts internal denoising representations throughout reverse diffusion. 
To validate dynamic adaptation, we added four GCI fusion comparisons, Correct/Fixed/Shuffled timestep sensitivity experiments, and gate-strength-versus-timestep curves. These results provide quantitative and behavioral evidence of timestep-dependent feature interaction.

2. Anatomical prior definition and data integrity. We have explicitly defined the anatomical prior as learned multi-scale feature representations extracted from the upsampled LR input, without requiring an external atlas, segmentation mask, or additional MRI modality. 
For IXI-T1, all 581 subjects were partitioned at the subject level (349/116/116) before slice extraction, preventing subject overlap across subsets. We have also identified and described the Brain Tumor MRI Dataset and clarified its original training/testing partition.

3. Training details and quantitative consistency. We have expanded the implementation details to specify the training configuration, optimization settings, diffusion parameters, and evaluation protocol. We have also rechecked the quantitative results, including the PSNR–MSE relationship 
and the repeated RCAN MSE entries across scales, to ensure consistent metric computation and reporting.

4. Baselines and ablation studies. We introduced a Bicubic interpolation baseline on 1,000 matched IXI-T1 test pairs and clarified the role of the existing deep-learning baselines. Our ablation study includes a baseline and leave-one-component-out configurations for HFSP, GCI, and TANAF. 
We have further clarified the experimental scope and strengthened the discussion of the individual and complementary contributions of these components.

We believe these revisions substantially improve the methodological clarity, reproducibility, and experimental support of ACP-DiffSR.

Table 5. Reconstruction quality of four GCI variants on 1,000 test samples. Results are reported as mean ± standard deviation.

| Method                   |        PSNR (dB) |            SSIM |                 MAE |                HFEN | Inference time (s) |
|:-------------------------|-----------------:|----------------:|--------------------:|--------------------:|-------------------:|
| Ungated Fusion           |     27.31 ± 4.96 |     0.86 ± 0.10 |     0.0301 ± 0.0172 |     0.0923 ± 0.0503 |        6.22 ± 0.73 |
| Fixed Fusion             |     27.34 ± 4.97 |     0.86 ± 0.10 |     0.0300 ± 0.0172 |     0.0919 ± 0.0502 |        5.91 ± 0.87 |
| Feature-dependent GCI    |     27.46 ± 5.00 |     0.86 ± 0.10 | **0.0296 ± 0.0171** |     0.0906 ± 0.0505 |        5.09 ± 0.69 |
| Timestep-conditioned GCI | **27.46 ± 5.04** | **0.86 ± 0.10** |     0.0297 ± 0.0172 | **0.0905 ± 0.0505** |        4.81 ± 1.25 |

4.5 Ablation Study on GCI Variants
To examine the influence of different feature fusion strategies in the Gated Conditional Interaction (GCI) module, four variants were compared: Ungated Fusion, Fixed Fusion, Feature-dependent GCI, and Timestep-conditioned GCI. 
All experiments were conducted on the same 1,000 test samples. Reconstruction quality was assessed using PSNR, SSIM, MAE, MSE, and HFEN, together with average inference time.

As reported in Table 5, Ungated Fusion provides the baseline performance, with a PSNR of 27.31 dB and an SSIM of 0.86. Introducing Fixed Fusion produces a modest improvement, with PSNR increasing to 27.34 dB. 
MAE and HFEN also decrease slightly, indicating improved feature integration compared with direct ungated fusion.

Feature-dependent GCI further improves reconstruction performance, achieving a PSNR of 27.46 dB and an MAE of 0.0296. It also yields an HFEN of 0.0906. These results show the benefit of adapting feature contributions according to the extracted feature representations. T
he corresponding inference time is reduced to 5.09 s, compared with 6.22 s for Ungated Fusion.

Timestep-conditioned GCI achieves comparable reconstruction quality, with a PSNR of 27.46 dB and an SSIM of 0.86. Its MAE and HFEN are 0.0297 and 0.0905, respectively. More notably, it achieves the shortest average inference time of 4.81 s among the four variants. 
Compared with Ungated Fusion, this represents a reduction of approximately 22.7\% in inference time. It is also approximately 5.5\% faster than Feature-dependent GCI.

The comparison between Feature-dependent GCI and Timestep-conditioned GCI is particularly relevant. Both variants achieve similar reconstruction metrics, while timestep conditioning further reduces the average inference time. 
This result highlights the role of diffusion timestep information in regulating feature interaction throughout the reconstruction process.

Based on these results, Timestep-conditioned GCI was selected as the final fusion strategy in ACP-DiffSR. It provides a favorable balance between reconstruction quality and computational efficiency, making it suitable for the proposed conditional diffusion framework.

Table 6. Sensitivity analysis of timestep conditioning on 1000 test samples.

| Condition   |        PSNR (dB) |            SSIM |                 MSE |                HFEN |Inference time (s) |
|:------------|-----------------:|----------------:|--------------------:|--------------------:|------------------:|
| Correct     | **27.46 ± 5.04** | **0.86 ± 0.10** |     0.0031 ± 0.0029 | **0.0907 ± 0.0505** |     5.837 ± 0.969 |
| Fixed       |     26.85 ± 4.16 |     0.81 ± 0.07 |     0.0031 ± 0.0027 |     0.0975 ± 0.0495 |     5.827 ± 0.973 |
| Shuffled    |     27.25 ± 4.44 |     0.82 ± 0.07 | **0.0030 ± 0.0027** |     0.0945 ± 0.0492 |     5.836 ± 0.971 |


4.6 Sensitivity Analysis of Timestep Conditioning

To investigate the effect of timestep conditioning on reconstruction performance, three settings were evaluated: Correct, Fixed, and Shuffled. The evaluation was conducted on 1,000 test samples using PSNR, SSIM, MSE, and HFEN as reconstruction metrics. Average inference time was also recorded.

As reported in Table 6, the Correct condition achieves the highest PSNR of 27.46 dB and SSIM of 0.86, together with the lowest HFEN of 0.0907. Compared with the Fixed condition, it improves PSNR by 0.61 dB and SSIM by 0.05. 
Compared with the Shuffled condition, the improvements are approximately 0.22 dB and 0.04, respectively. These results indicate that maintaining consistency between timestep information and the diffusion process is important for preserving structural details during reconstruction.

Although the Shuffled condition achieves the lowest MSE of 0.0030, its PSNR, SSIM, and HFEN remain inferior to those of the Correct condition. This suggests that timestep alignment has a more consistent benefit across multiple reconstruction metrics than relying on pixel-wise error alone.

The average inference times are comparable across all three settings, ranging from 5,827 to 5,837 ms. Therefore, the improvement in reconstruction quality under the Correct condition is achieved without a noticeable increase in computational cost.

Overall, these results demonstrate that correctly aligned timestep conditioning contributes to improved reconstruction fidelity. This finding further supports the use of timestep-conditioned feature interaction in the proposed ACP-DiffSR framework.


Gate Strength vs. Diffusion Timestep

![Gate Strength vs. Diffusion Timestep](images/gate_strength_vs_timestep.png)

*Mean GCI gate activation under Correct, Fixed, and Shuffled timestep conditioning strategies during the reverse diffusion process.*

To further examine the behavior of the GCI module, the figure illustrates the variation in mean gate activation under three timestep conditioning strategies during the reverse diffusion process.

Under the Correct setting, the gate activation exhibits a clear stage-dependent variation. It gradually increases as the diffusion timestep decreases from 100 to approximately 30, reaching a peak activation of around 0.196, before decreasing toward the final reconstruction stage. 
In contrast, the Fixed setting produces a relatively smooth activation profile, with only minor changes across intermediate timesteps. The Shuffled setting exhibits more pronounced fluctuations, indicating that mismatched timestep information alters the gate response throughout the diffusion process.

These observations suggest that timestep conditioning influences how conditional features are integrated at different stages of reverse diffusion. In particular, the distinct activation patterns under Correct, 
Fixed, and Shuffled settings provide additional evidence that the GCI module responds to timestep information rather than relying on a constant feature fusion strategy. Combined with the quantitative sensitivity results, 
this analysis supports the role of timestep-aware gating in regulating conditional feature interaction during MRI reconstruction.

Table 3. Ablation study of HFSP, GCI, and TANAF on the IXI-T1 dataset under ×2 super-resolution.

| Configuration      | PSNR (dB) |     SSIM |        RMSE |        HFEN |
|:-------------------|----------:|---------:|------------:|------------:|
| Baseline (w/o all) |     24.06 |     0.79 |      0.0626 |      0.1098 |
| w/o HFSP           |     26.11 |     0.85 |      0.0494 |      0.0746 |
| w/o GCI            |     24.66 |     0.81 |      0.0584 |      0.0814 |
| w/o TANAF          |     25.96 |     0.83 |      0.0503 |      0.0739 |
| **Full model**     | **27.62** | **0.90** |  **0.0415** |  **0.0732** |

4.4 Ablation Study

To evaluate the contributions of HFSP, GCI, and TANAF, we conducted ablation experiments by removing each component individually from the complete ACP-DiffSR framework. The quantitative results are presented in Table~\ref{tab:ablation}.

The baseline achieves 24.06 dB PSNR and 0.79 SSIM, with an HFEN of 0.1098. The full model improves these metrics to 27.62 dB, 0.90, and 0.07328, respectively. Removing HFSP reduces PSNR to 26.11 dB and increases HFEN to 0.0746, indicating 
its contribution to high-frequency anatomical detail reconstruction. Without GCI, PSNR drops to 24.66 dB and SSIM to 0.81, representing the largest performance degradation among the three ablation settings. This highlights the importance of gated anatomical feature injection. 
Removing TANAF also reduces PSNR to 25.96 dB and SSIM to 0.83, demonstrating the contribution of timestep-aware feature modulation to the reverse diffusion process.

Overall, the three components contribute to different aspects of reconstruction. HFSP provides high-frequency anatomical information, GCI regulates the injection of conditional features, and TANAF adapts intermediate feature representations to diffusion timesteps. 
Their integration enables ACP-DiffSR to achieve improved reconstruction accuracy and structural fidelity.