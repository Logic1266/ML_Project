![DualKR · Food image classification with FoodCLIP and DINOv3](assets/dualkr.png)

<p align="center">
  <strong><a href="https://github.com/Logic1266/ML_Project/releases/download/v1.0.0/vision-backbones-v1.zip">Download both encoders · 420.3 MB</a></strong>
  &nbsp; · &nbsp; <a href="https://github.com/Logic1266/ML_Project/releases/tag/v1.0.0">Release v1.0.0</a>
  &nbsp; · &nbsp; <a href="README.zh-CN.md">简体中文</a>
</p>

**DualKR** predicts a meal’s recorded diet category from one photograph. It combines two frozen vision Transformers with hierarchical kernel ridge classifiers to distinguish **vegan**, **vegetarian** and **non-vegetarian** meals. The only input at prediction time is the photo.

## Results on MLEnd Yummy II

| Accuracy | Macro F1 | Balanced accuracy | Vegan recall |
| :---: | :---: | :---: | :---: |
| **84.96%** | **71.76%** | **72.21%** | **72.13%** |

These are training-set cross-validation results for the full DualKR classifier. We averaged **60 folds** equally across 12 repeats of five-fold validation. All 4,328 photos appeared in validation once per repeat. Each of the 324 contributors stayed on one side of each split.

**Where did the gains come from?** With the same class-weighted linear ridge classifier, replacing colour and texture histograms with FoodCLIP features raised macro F1 from 42.19% to 64.83%. The full DualKR system reached 71.76% and improved recall for all three classes over the histogram baseline.

## How DualKR reads a meal

![One photo goes to FoodCLIP at 336 px and DINOv3 at 448 px. DualKR combines 6,912 global features with specialist scores for three diet categories.](assets/pipeline.png)

1. **Encode the whole dish.** FoodCLIP brings food-specific features. DINOv3 captures visual structure. Both encoders stay frozen, so experiments can reuse their outputs.
2. **Look for local clues.** DualKR normalises seven feature groups separately and combines them into a 6,912-dimensional vector. A specialist classifier also examines regions of the photo for signs of meat.
3. **Make two decisions.** The first decision checks for a non-vegetarian meal. The second distinguishes vegan from vegetarian. The Balanced rule adjusts these two decision thresholds using the model’s scores.

## Finding more vegan meals

Keeping the fitted model and scores fixed, switching from the highest score (argmax) to Balanced raised vegan recall from **58.33% to 72.13%**. The gain appeared in **all 12 repeats**.

![Vegan recall for each five-fold repeat. Balanced gained 13.80 percentage points over argmax, with a paired 95% bootstrap interval of 11.56 to 16.06 points.](assets/vegan-recall.png)

Each line pairs the two decisions on the same photographs. The 95% interval comes from 2,000 paired bootstrap samples, resampling whole contributors.

## Encoder weights

[**Download vision-backbones-v1.zip**](https://github.com/Logic1266/ML_Project/releases/download/v1.0.0/vision-backbones-v1.zip) · [Release notes](https://github.com/Logic1266/ML_Project/releases/tag/v1.0.0) · [SHA-256](SHA256SUMS)

The public download contains the two frozen visual encoders used by DualKR. The fitted classification heads and reference features live separately in the evaluation package. The encoders use blockwise six-bit storage for large weight tensors and floating-point computation at inference.

| Visual encoder | Input size | File in the archive |
| --- | ---: | --- |
| [FoodCLIP ViT-L/14](https://huggingface.co/gurentan/Foodclip-vit-L-14-336/tree/478a6c520c149a77251b0ef98d3ff5127fc6499e) | 336 × 336 | `food.safetensors` |
| [Meta DINOv3 ViT-L/16 via timm](https://huggingface.co/timm/vit_large_patch16_dinov3.lvd1689m/tree/30c1109559f65dea34316b0d4842d35c5771fe11) | 448 × 448 | `dinol.safetensors` |

<details>
<summary><strong>Download and verify the archive</strong></summary>

On Linux, run these commands from the repository root with the included `SHA256SUMS` file.

```sh
curl -fL -o vision-backbones-v1.zip https://github.com/Logic1266/ML_Project/releases/download/v1.0.0/vision-backbones-v1.zip
sha256sum -c SHA256SUMS
```

On Windows, download the ZIP above and run this in PowerShell from its folder. A match returns `True`.

```powershell
(Get-FileHash .\vision-backbones-v1.zip -Algorithm SHA256).Hash -eq '5f56b357d0cbd1943ff15331f4b12226cca89eaaeb6d25e8f22e6f58c643061a'
```

</details>

The study uses [MLEnd Yummy II](https://mlenddatasets.github.io/). The archive credits FoodCLIP by gurentan, Meta DINOv3 and timm, and includes source revisions, conversion notes and the applicable licences.
