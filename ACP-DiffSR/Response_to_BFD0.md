
Response to Comment

1.	Several core ideas overlap with existing concepts, including timestep-aware conditioning, gated fusion and FiLM-like affine modulation, and NAFNet-style activation-free blocks with simple gating. The authors should clarify the methodological 
novelty specific to MRI super-resolution and explain how the proposed framework advances beyond a combination of known components.

**Response to Comment 1:**

Thank you for this insightful comment. We agree that several individual operations adopted in ACP-DiffSR, including timestep-aware conditioning, gated feature fusion, FiLM-like affine modulation, and activation-free feature interactions, have been explored in previous studies. 
We do not claim these underlying operations as entirely novel. Instead, our contribution lies in their task-specific formulation and coordinated integration for single-contrast brain MRI super-resolution.

Specifically, the proposed framework consists of three complementary components:

1. **High-Frequency Structure Prompt (HFSP):** HFSP extracts high-frequency anatomical information from the upsampled LR MRI and constructs structural prompts to guide the recovery of fine-scale anatomical details. These prompts provide explicit structural conditioning 
rather than relying solely on intensity-based feature representations.

2. **Gated Condition Injection (GCI):** GCI adaptively regulates the injection of anatomical conditions into intermediate diffusion features. Although its gating and affine modulation mechanisms are related to existing gated fusion and FiLM approaches, 
its specific role is to control the contribution of LR-derived anatomical conditions during diffusion reconstruction while preserving the original diffusion features. We further investigate ungated fusion, fixed fusion, feature-dependent GCI, 
and timestep-conditioned GCI to examine the effect of different condition-injection strategies.

3. **Time-Aware Nonlinear Activation-Free (TANAF):** TANAF incorporates diffusion timestep information into the activation-free feature transformation process. Although its underlying design is related to NAFNet, 
its purpose in ACP-DiffSR is to adapt intermediate feature representations to the evolving denoising stages.

To further clarify the methodological contributions, we have examined the individual and complementary effects of HFSP, GCI, and TANAF through component-wise ablation experiments. 
We also conducted comparisons among four GCI variants and timestep-conditioning sensitivity experiments using Correct, Fixed, and Shuffled conditions. In addition, gate-strength visualizations were used to investigate the response of GCI across different diffusion timesteps.

These results provide evidence that the three components serve complementary roles in structural information extraction, anatomical condition injection, and diffusion-stage-dependent feature transformation.

We have revised the methodological descriptions and novelty claims throughout the manuscript to distinguish the MRI-specific conditioning strategy from the established underlying operations. 
We sincerely appreciate the reviewer’s suggestion, which has helped us clarify the methodological contributions of ACP-DiffSR.


2.	The effect of dynamic anatomical guidance is not sufficiently validated. In the GCI equations on page 2, the gate is computed from diffusion features and conditioning inputs without an explicit timestep input. 
Although the gate may vary indirectly as diffusion features change, the paper does not show whether it learns a meaningful guidance strategy across denoising stages. Comparisons among fixed fusion, ungated fusion, 
feature-dependent gating, and explicitly timestep-conditioned gating under matched parameter budgets would help clarify this point. The authors could also examine gate values or guidance strength across timesteps and test the effect of fixing or shuffling the timestep condition.
Response: Thanks for the comment. Following the suggestions of the reviewer, we have made a series of improvements in the revised version. These improvements are as follows:

**Response to Comment 2:**

Table 5. Reconstruction quality of four GCI variants on 1,000 test samples. Results are reported as mean ± standard deviation.

| Method                   |        PSNR (dB) |            SSIM |                 MAE |                HFEN | Inference time (s) |
|:-------------------------|-----------------:|----------------:|--------------------:|--------------------:|-------------------:|
| Ungated Fusion           |     27.31 ± 4.96 |     0.86 ± 0.10 |     0.0301 ± 0.0172 |     0.0923 ± 0.0503 |        6.22 ± 0.73 |
| Fixed Fusion             |     27.34 ± 4.97 |     0.86 ± 0.10 |     0.0300 ± 0.0172 |     0.0919 ± 0.0502 |        5.91 ± 0.87 |
| Feature-dependent GCI    |     27.43 ± 5.00 |     0.86 ± 0.10 | **0.0296 ± 0.0171** |     0.0906 ± 0.0505 |        5.09 ± 0.69 |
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




![Gate Strength vs. Diffusion Timestep](images/gate_strength_vs_timestep.png)
Fig. 4 Variation in mean GCI gate activation under different timestep conditioning strategiesduring the reverse diffusion process. Mean GCI gate activation under Correct, Fixed, and Shuffled timestep conditioning strategies during the reverse diffusion process.

To further examine the behavior of the GCI module, the figure illustrates the variation in mean gate activation under three timestep conditioning strategies during the reverse diffusion process.

Under the Correct setting, the gate activation exhibits a clear stage-dependent variation. It gradually increases as the diffusion timestep decreases from 100 to approximately 30, reaching a peak activation of around 0.196, before decreasing toward the final reconstruction stage. 
In contrast, the Fixed setting produces a relatively smooth activation profile, with only minor changes across intermediate timesteps. The Shuffled setting exhibits more pronounced fluctuations, indicating that mismatched timestep information alters the gate response throughout the diffusion process.

These observations suggest that timestep conditioning influences how conditional features are integrated at different stages of reverse diffusion. In particular, the distinct activation patterns under Correct, 
Fixed, and Shuffled settings provide additional evidence that the GCI module responds to timestep information rather than relying on a constant feature fusion strategy. Combined with the quantitative sensitivity results, 
this analysis supports the role of timestep-aware gating in regulating conditional feature interaction during MRI reconstruction.

3. Comparisons with the closest prior work are insufficient. The paper should discuss or compare against Eg-Diff and prior high-frequency diffusion methods for MRI super-resolution. Differences in input conditions, such as single- versus multi-contrast MRI, 
should be clearly stated, and results obtained under different settings should not be compared directly.

**Response to Comment 3:**

Thank you for this valuable suggestion. We agree that the original manuscript did not sufficiently discuss closely related diffusion-based MRI super-resolution methods, particularly Eg-Diff and high-frequency diffusion approaches.

In the revised manuscript, we have substantially expanded the Related Work section to include a discussion of Eg-Diff, DiffMSR, and recent high-frequency diffusion prior modeling. We clarify their respective contributions, including multi-contrast edge-guided feature injection, latent high-frequency prior generation, and wavelet-based frequency decomposition.

Importantly, we have clarified the differences in input conditions. Eg-Diff is designed for multi-contrast MRI SR and exploits complementary information from multiple MRI contrasts, whereas ACP-DiffSR operates using a single LR MRI contrast without requiring an additional reference modality. We have also clarified that the degradation protocols differ: our experiments employ bicubic downsampling, whereas Eg-Diff uses k-space truncation. Therefore, their reported quantitative results are not directly comparable.

Although Eg-Diff is highly relevant to our work, its publicly accessible implementation was not available to us, preventing a reproducible comparison under identical experimental conditions. We therefore discuss its methodology and contributions in detail without reporting cross-paper numerical comparisons.

We have additionally introduced a comparative summary of existing anatomical guidance strategies to clarify the distinction between prior approaches and ACP-DiffSR, particularly its LR-derived multi-scale anatomical representations and timestep-conditioned GCI mechanism.

We sincerely appreciate the reviewer’s suggestion, which has helped us better position the contributions of our work.

2 Related Work

2.1 Diffusion-based MRI Super-Resolution

Diffusion models have been increasingly explored for MRI super-resolution (SR) by formulating reconstruction as an iterative denoising process. Existing methods investigate different strategies to improve reconstruction fidelity and computational efficiency, 
including arbitrary-scale reconstruction [9], latent diffusion for multi-contrast MRI SR [10], partial diffusion for efficient sampling [11], and progressive k-space reconstruction with diffusion denoising [12]. 
Despite these advances, accurately recovering fine anatomical structures while maintaining consistency with the LR observation remains a major challenge.

Recent studies have further investigated the integration of high-frequency information into diffusion-based MRI SR. DiffMSR [13] employs a compact latent diffusion model to generate high-frequency prior representations, 
which are subsequently exploited by a Prior-Guide Large Window Transformer for reconstruction. More recently, Guan et al. [14] proposed a discriminative-constrained high-frequency diffusion prior framework for cerebral MRI SR. 
Their method decomposes MRI images into low- and high-frequency components using wavelet transforms and employs conditional latent diffusion to generate high-frequency details guided by LR information. The generated high-frequency representations are 
then integrated with LR features through a discriminative decoder.

Another closely related approach is Eg-Diff [15], which introduces an edge-guided conditional diffusion framework for multi-contrast MRI SR. It employs contrast-adaptive edge extraction and hierarchical high-frequency feature injection to 
preserve anatomical boundaries. Furthermore, contrast-weighted gating and K-selective balanced attention are introduced to adaptively integrate complementary information from different MRI contrasts. A proactive activation strategy is also developed 
to incorporate edge features into the reverse diffusion process. These designs demonstrate the importance of adaptive anatomical guidance and cross-contrast feature interaction in diffusion-based reconstruction.

Although these methods have demonstrated the effectiveness of high-frequency modeling and adaptive anatomical guidance, their conditioning strategies and input requirements differ from those of ACP-DiffSR. In particular, ACP-DiffSR focuses on single-contrast MRI SR, 
where anatomical information is extracted directly from the upsampled LR observation without requiring an additional reference contrast. Rather than generating high-frequency components independently through frequency-domain diffusion, 
ACP-DiffSR integrates multi-scale anatomical representations and high-frequency structural prompts into a unified conditional diffusion framework. Its Gated Conditional Interaction (GCI) module further incorporates diffusion timestep information to regulate the interaction between anatomical conditions and intermediate diffusion features throughout the reverse process.

2.2 Anatomical Guidance for MRI Reconstruction
Anatomical priors have been widely investigated in MRI reconstruction to improve structural consistency and preserve fine anatomical details. Existing approaches typically derive guidance from edge maps, segmentation information, complementary MRI contrasts, 
or learned feature representations. High-frequency prior modeling [16] explicitly exploits frequency-domain information to enhance the recovery of fine structures, whereas disentangled conditional diffusion models [17] and edge-guided approaches 
\cite{b15,b25} incorporate structural information into the reconstruction process. Transformer-based contextual matching [18] and score-based generative models [19] further exploit contextual dependencies and image distributions.

In particular, multi-contrast methods such as Eg-Diff [15] utilize complementary anatomical information from different MRI contrasts, whereas frequency-domain approaches [20] explicitly model high-frequency components to improve structural reconstruction. 
These strategies provide valuable anatomical information but differ in their requirements for input modalities and prior representations.

In contrast, ACP-DiffSR is designed to reconstruct high-resolution images from a single LR MRI contrast. A hierarchical anatomical encoder extracts multi-scale feature representations directly from the upsampled LR input, 
while the High-Frequency Structural Prompt (HFSP) module provides complementary edge and gradient information. The GCI module adaptively regulates the injection of these conditional features according to the current diffusion timestep, 
and the Timestep-Aware NAF (TANAF) module further modulates intermediate feature representations throughout the reverse diffusion process. By integrating these components, ACP-DiffSR establishes a unified framework for single-contrast MRI SR 
with input-derived anatomical guidance and timestep-aware feature interaction.

4. The ablation study does not isolate the contributions of individual components. Table 3 adds HFSP, GCI, and TANAF sequentially, so it does not establish the effect of each component in other combinations or demonstrate that time-adaptive guidance is responsible for the observed gains.
   
**Response to Comment 4:**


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


5. There are some presentation inconsistencies. The title uses ACP-DIFFSR, whereas the main text and tables use ACP-DiffSR; In addition, the MSE values in Table 2 use inconsistent decimal precision: for example, 0.002 appears alongside 0.0025 and 0.0021 in the same column. Consistent precision would improve readability.
If the authors address these concerns, particularly those regarding novelty and the validation of dynamic anatomical guidance, I would be willing to raise my score.
Response: Thanks for the comment. Following the suggestions of the reviewer, we have made a series of improvements in the revised version. These improvements are as follows:

**Response to Comment 5:**

Thank you for pointing out these presentation inconsistencies. We have carefully revised the manuscript to improve its consistency and readability.

First, regarding the naming convention, the difference between “ACP-DIFFSR” in the title and “ACP-DiffSR” in the main text and tables is due to the manuscript formatting style, which automatically converts the title to uppercase. The proposed method has a consistent official name, **ACP-DiffSR**, throughout the manuscript. We have standardized the source text accordingly, while retaining the required title formatting.

Second, we have revised the numerical formatting in Table 2 to ensure consistent decimal precision throughout the MSE column. All MSE values are now reported to four decimal places, including trailing zeros where necessary (e.g., 0.0020, 0.0025, and 0.0021). This change improves readability without altering the underlying experimental results.

Furthermore, in response to the broader concerns regarding novelty and the validation of dynamic anatomical guidance, we have strengthened the experimental analysis by including component-wise ablation studies, comparisons of four GCI fusion strategies, timestep-conditioning sensitivity experiments, and a visualization of GCI gate activation across diffusion timesteps. These additional analyses provide further evidence of the contributions of the proposed modules and the role of timestep-aware gating in dynamically regulating conditional feature interaction.

We sincerely appreciate the reviewer’s constructive suggestions, which have helped improve the clarity and presentation of our manuscript.




