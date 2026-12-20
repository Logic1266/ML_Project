![DualKR · 用 FoodCLIP 和 DINOv3 从一张照片识别饮食类别](assets/dualkr.png)

<p align="center">
  <strong><a href="https://github.com/Logic1266/ML_Project/releases/download/v1.0.0/vision-backbones-v1.zip">下载两份编码器权重 · 420.3 MB</a></strong>
  &nbsp; · &nbsp; <a href="https://github.com/Logic1266/ML_Project/releases/tag/v1.0.0">v1.0.0 发布页</a>
  &nbsp; · &nbsp; <a href="README.md">English</a>
</p>

**DualKR** 用一张餐食照片预测数据集记录的三种饮食类别，分别是**纯素、素食和非素食**。它将两个冻结的视觉 Transformer 与分层核岭分类器结合，预测时只需输入照片。

## 在 MLEnd Yummy II 上的表现

| 准确率 | 宏平均 F1 | 平衡准确率 | 纯素召回率 |
| :---: | :---: | :---: | :---: |
| **84.96%** | **71.76%** | **72.21%** | **72.13%** |

以上是完整 DualKR 分类器在训练集上的分组交叉验证结果。实验按照片贡献者分组，重复 12 轮五折验证，对 **60 折**的指标等权平均。每轮中，4,328 张照片各参加一次验证。324 位贡献者中，每个人的照片在同一折里都只出现在拟合或验证的一侧。

**性能提升来自哪里？** 保持类别加权线性岭分类器不变，将颜色和纹理直方图换成 FoodCLIP 特征后，宏平均 F1 从 42.19% 提高到 64.83%。完整的 DualKR 达到 71.76%，三个类别的召回率都高于直方图基线。

## 一张照片如何得到分类结果

![照片分别以 336 和 448 像素输入 FoodCLIP 和 DINOv3。模型结合 6,912 维全局特征和专用分类器的分数，预测三种饮食类别。](assets/pipeline.png)

1. **观察整道菜。** FoodCLIP 提取食物相关特征，DINOv3 捕捉视觉结构。两个编码器保持冻结，不同实验可以复用提取好的特征。
2. **寻找局部线索。** DualKR 分别归一化七组特征，合成 6,912 维向量。专用分类器还会查看照片的局部区域，寻找肉类线索。
3. **分两步判断。** 模型先判断是否为非素食，再区分纯素与素食。Balanced 规则根据模型分数调整这两步的决策阈值。

## 让更多纯素餐食被识别出来

固定训练好的模型和预测分数，只把决策方式从直接选择得分最高的类别（Argmax）改为 Balanced，纯素召回率就从 **58.33% 提高到 72.13%**。**12 轮验证中每轮都有提升。**

![12 轮配对验证中，Balanced 相对 Argmax 的纯素召回率平均提高 13.80 个百分点，95% 配对自助法置信区间为 11.56 到 16.06 个百分点。](assets/vegan-recall.png)

图中每条竖线连接两种决策方式在同一轮五折验证中的平均结果。实验以贡献者为单位进行 2,000 次配对自助抽样，得到的提升幅度为 **13.80 个百分点**，95% 置信区间为 **11.56 至 16.06 个百分点**。

## 编码器权重

[**下载 vision-backbones-v1.zip**](https://github.com/Logic1266/ML_Project/releases/download/v1.0.0/vision-backbones-v1.zip) · [发布说明](https://github.com/Logic1266/ML_Project/releases/tag/v1.0.0) · [SHA-256 校验值](SHA256SUMS)

公开下载包含 DualKR 使用的两份冻结视觉编码器权重。训练好的分类头和参考特征另存于评估包。编码器中的大型权重张量采用分块 6 位存储，推理时使用浮点计算。

| 视觉编码器 | 输入尺寸 | 压缩包内文件 |
| --- | ---: | --- |
| [FoodCLIP ViT-L/14](https://huggingface.co/gurentan/Foodclip-vit-L-14-336/tree/478a6c520c149a77251b0ef98d3ff5127fc6499e) | 336 × 336 | `food.safetensors` |
| [Meta DINOv3 ViT-L/16，来自 timm](https://huggingface.co/timm/vit_large_patch16_dinov3.lvd1689m/tree/30c1109559f65dea34316b0d4842d35c5771fe11) | 448 × 448 | `dinol.safetensors` |

<details>
<summary><strong>下载并校验压缩包</strong></summary>

在 Linux 上，进入含有 `SHA256SUMS` 的仓库根目录后运行以下命令。

```sh
curl -fL -o vision-backbones-v1.zip https://github.com/Logic1266/ML_Project/releases/download/v1.0.0/vision-backbones-v1.zip
sha256sum -c SHA256SUMS
```

在 Windows 上，先点击上方链接下载压缩包，再从下载目录打开 PowerShell。运行以下命令，返回 `True` 即表示校验通过。

```powershell
(Get-FileHash .\vision-backbones-v1.zip -Algorithm SHA256).Hash -eq '5f56b357d0cbd1943ff15331f4b12226cca89eaaeb6d25e8f22e6f58c643061a'
```

</details>

本研究使用 [MLEnd Yummy II](https://mlenddatasets.github.io/) 数据集。感谢 gurentan 的 FoodCLIP、Meta 的 DINOv3 以及 timm 项目。压缩包附有来源版本、转换说明和相应的许可证。
