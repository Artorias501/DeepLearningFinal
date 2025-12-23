# 深度学习期末作业

基于两个近年来在计算机视觉领域具有代表性的技术：**Grounding DINO** 和 **Segment Anything Model（SAM）**，并采用 IDEA-Research 开源的集成项目 **Grounded-Segment-Anything** 进行实验与复现。

## 论文来源

### 1. Grounding DINO：文本引导的开放词汇目标检测

**Grounding DINO** 是一种支持开放词汇（open-vocabulary）目标检测的模型，核心思想是将**图像特征与文本特征对齐到同一表示空间**，从而实现“用一句自然语言在图像中找目标”的能力。

- **论文名称**：*Grounding DINO: Marrying DINO with Grounded Pre-Training for Open-Set Object Detection*
- **作者**：Shilong Liu et al.（IDEA Research 等）
- **发表时间**：2023 年（arXiv 预印本，后续相关工作发表于顶会）
- **论文链接**：[Grounding DINO（arXiv）](https://arxiv.org/abs/2303.05499)

传统的目标检测器通常只能识别固定类别（例如 COCO 的 80 类），难以扩展到任意新类别。Grounding DINO 在 DINO 系列检测框架基础上，结合大规模图文对数据进行预训练，使模型学会将**文本描述**（如 “a red car”、“a person on a bike”）与图像区域进行匹配，从而实现**开放集合（open-set）目标检测**。在推理阶段，只需要输入图像和任意文本提示（text prompt），模型就能给出对应的检测框和匹配分数。

------

### 2. Segment Anything Model（SAM）：通用图像分割

**Segment Anything Model（SAM）** 是 Meta AI 提出的通用图像分割模型，目标是“**分割一切（Segment Anything）**”。SAM 在一个规模极大的分割数据集 SA-1B 上预训练，具备很强的**泛化能力**和**交互式分割能力**。

- **论文名称**：*Segment Anything*
- **作者**：Alexander Kirillov et al.（Meta AI）
- **发表会议**：CVPR 2023
- **论文链接**：[Segment Anything（arXiv）](https://arxiv.org/abs/2304.02643)

与传统为特定任务/数据集设计的分割模型不同，SAM 通过统一的“**prompt-based 分割接口**”来接受各种提示信息，例如：

- 点击前景/背景点；
- 给出粗略边界框；
- 输入已有的掩膜等。

模型根据这些提示生成对应的高质量分割掩膜。由于在大规模多样数据上预训练，SAM 在面对未见过的新场景、新物体时也有较好的表现。

## 采用的开源项目

使用 IDEA-Research 提供的 **Grounded-Segment-Anything**：

- **项目名称**：Grounded-Segment-Anything

- **GitHub 地址**：https://github.com/IDEA-Research/Grounded-Segment-Anything

## 我的复现

### 配置python环境

在conda中配置虚拟环境

安装需要的软件包（根据项目中的requirements.txt)

![image-20251223185815687](assets/image-20251223185815687.png)

![image-20251223185916802](assets/image-20251223185916802.png)

## 运行官方README中的示例

激活虚拟环境后运行命令

```cmd
python grounded_sam_demo.py ^
  --config GroundingDINO/groundingdino/config/GroundingDINO_SwinT_OGC.py ^
  --grounded_checkpoint groundingdino_swint_ogc.pth ^
  --sam_checkpoint sam_vit_h_4b8939.pth ^
  --input_image assets/demo1.jpg ^
  --output_dir "outputs" ^
  --box_threshold 0.3 ^
  --text_threshold 0.25 ^
  --text_prompt "bear" ^
  --device "cuda"
```

![image-20251223190242886](assets/image-20251223190242886-1766487763783-1.png)

虽然有一些报错，但还是成功运行

在outputs文件夹下查看输出，与预期一致

![image-20251223190335961](assets/image-20251223190335961.png)

## 运行自己的示例

从网上随便找一张汽车的图片

将命令改为

```cmd
python grounded_sam_demo.py ^
  --config GroundingDINO/groundingdino/config/GroundingDINO_SwinT_OGC.py ^
  --grounded_checkpoint groundingdino_swint_ogc.pth ^
  --sam_checkpoint sam_vit_h_4b8939.pth ^
  --input_image assets/mycar.jpg ^ #图片变成了mycar
  --output_dir "outputs/mycar" ^   #输出目录变成了mycar
  --box_threshold 0.3 ^
  --text_threshold 0.25 ^
  --text_prompt "car" ^ #提示词变成了car
  --device "cuda"
```

结果无误

![image-20251223191030664](assets/image-20251223191030664.png)
