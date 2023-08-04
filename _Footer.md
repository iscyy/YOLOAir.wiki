# YOLO网络模型具体改进方式教程及原理参考

## 最新创新点改进 （推荐🌟🌟🌟🌟🌟🌟🌟）YOLOAir项目中没有集成的，仅在下列博客中

🔥 《芒果书》系列改进专栏内的改进文章，均包含多种模型改进方式，均适用于`YOLOv3` 、`YOLOv4` 、 `YOLOR` 、 `YOLOX` 、`YOLOv5` 、 `YOLOv7` 、 `YOLOv8`   改进（重点）！！！  

专栏地址：[独家全网首发专栏《芒果改进YOLO高阶指南》💡](https://blog.csdn.net/qq_38668236/category_12232483.html)

专栏地址：[独家全网首发专栏《芒果改进YOLO进阶指南》](https://blog.csdn.net/qq_38668236/category_12078347.html)🥭

专栏地址：[独家全网首发专栏《目标检测YOLO改进指南》](https://blog.csdn.net/qq_38668236/article/details/127107802)🎈

专栏地址：[独家全网首发专栏《芒果YOLO轻量化网络改进》](https://blog.csdn.net/qq_38668236/category_12297451.html)🍇

专栏地址：[独家全网首发专栏《剑指YOLOv8原创改进》](https://blog.csdn.net/qq_38668236/category_12355905.html)🍊

专栏地址：[独家全网首发专栏《剑指YOLOv7原创改进》](https://blog.csdn.net/qq_38668236/category_12376115.html)🥝

专栏地址：[独家全网首发专栏《剑指YOLOv5原创改进》](https://blog.csdn.net/qq_38668236/category_12372497.html)🍉

🔥 专栏创新点教程 均有不少同学反应和我说已经在自己的数据集上有效涨点啦！！ 包括COCO数据集也能涨点   ，<font color="#FFA500">所有文章博客均包含改进源代码

#### 原创YOLO改进全系列【芒果书】详细目录更新中
#### 一、芒果改进YOLO高阶指南（推荐🌟🌟🌟🌟🌟）
专栏地址：[独家全网首发专栏《芒果改进YOLO高阶指南》](https://blog.csdn.net/qq_38668236/category_12232483.html)

专栏内容目录一览
| 🏆模型 | 🚀改进内容     | 🎈创新点改进类型   |
| ------------ | ---------- | ---------- |
| YOLOv8         | 👉[改进用于目标检测的渐近特征金字塔网络AsymptoticFPN](https://blog.csdn.net/qq_38668236/article/details/131621644)       | FPN特征融合     |
| YOLOv8         | 👉[最新原创XIoU_NMS改进点, 改进有效可以直接当做自己的原创改进点来写](https://blog.csdn.net/qq_38668236/article/details/131406079)       | 主干网络、Neck   |
| YOLOv8         | 👉[全网独家改进遮挡损失函数Repulsion Loss](https://blog.csdn.net/qq_38668236/article/details/131144827)       | 损失函数    |
| YOLOv8         | 👉[即插即用｜新颖轻量化非对称多级压缩LADH检测头，原创改进适配YOLOv8高效检测头](https://blog.csdn.net/qq_38668236/article/details/131037597)       | 检测头    |
| YOLOv8         | 👉[新颖的GhostSlimFPN范式网络结构](https://blog.csdn.net/qq_38668236/article/details/130989893)       | FPN结构    |
| YOLOv8         | 👉[高效 GhostNet 网络](https://blog.csdn.net/qq_38668236/article/details/130955834)       | 主干网络    |
| YOLOv8         | 👉[CFNet：即插即用｜原创改进结构显著提升检测性能，小目标检测涨点必备](https://blog.csdn.net/qq_38668236/article/details/130884776)       | 改进 原创    |
| YOLOv8         | 👉[独家原创改进最新PWConv核心结构｜CVPR2023](https://blog.csdn.net/qq_38668236/article/details/130741902)       | 改进 原创    |
| YOLOv8         | 👉[独家首发最新原创 EfficiCLNMS 改进点](https://blog.csdn.net/qq_38668236/article/details/130773933)       | 改进 NMS    |
| YOLOv8         | 👉[首发独家原创结构FasterNeXt｜CVPR2023](https://blog.csdn.net/qq_38668236/article/details/130740804)       | 原创 结构    |
| YOLOv8         | 👉[原创改进最新结构CBiF、BiFB 小目标检测涨点](https://blog.csdn.net/qq_38668236/article/details/130740323)       | 原创 网络    |
| YOLOv8         | 👉[主干系列BiFormer](https://blog.csdn.net/qq_38668236/article/details/130739952)       | 主干网络    |
| YOLOv8         | 👉[特征融合网络 BiFPN 结构](https://blog.csdn.net/qq_38668236/article/details/130655107)       | FPN 网络    |
| YOLOv8         | 👉[增加小检测头、Transformer检测头](https://blog.csdn.net/qq_38668236/article/details/130353112)       | 检测头    |
| YOLOv8         | 👉[首发全新改进RepFPN结构](https://blog.csdn.net/qq_38668236/article/details/130300454)       | FPN 结构    |
| YOLOv8         | 👉[首发原创全新 XIoU 损失函数](https://blog.csdn.net/qq_38668236/article/details/130210091)       | 损失函数   |
| YOLOv8         | 👉[全新 EfficiCLoss 损失函数](https://blog.csdn.net/qq_38668236/article/details/130182011)       | 损失函数    |
| YOLOv8         | 👉[最新结构 InceptionNeXt](https://blog.csdn.net/qq_38668236/article/details/129919463)       | 主干网络    |
| YOLOv8         | 👉[芒果YOLO改进｜YOLOv8改进代码原创大全集，全方位角度对YOLOv8模型进行改进，推荐🌟](https://blog.csdn.net/qq_38668236/article/details/130163293)       | 全新版本    |
| YOLOv8         | 👉[SCI期刊写作必备-生成YOLOv8等主流模型同款图表](https://blog.csdn.net/qq_38668236/article/details/131057614)       | 图表    |

| 🏆模型 | 🚀改进内容     | 🎈创新点改进类型   |
| ------------ | ---------- | ---------- |
| YOLOv5 / YOLOv7         | 👉[YOLO改进超过50种注意力机制，全篇共计30万字](https://blog.csdn.net/qq_38668236/article/details/129137111)       | 注意力机制    |
| YOLOv5 / YOLOv7         | 👉[最新结构 InceptionNeXt](https://blog.csdn.net/qq_38668236/article/details/129919463)       | 主干网络  |
| YOLOv5 / YOLOv7         | 👉[首发最新PWConv核心结构](https://blog.csdn.net/qq_38668236/article/details/129612393)       | 原创核心结构  |
| YOLOv5         | 👉[改进AFPN渐近特征金字塔网络](https://blog.csdn.net/qq_38668236/article/details/131624013)       | 主干网络  |
| YOLOv5         | 👉[独家首发最新原创XIoU_NMS改进](https://blog.csdn.net/qq_38668236/article/details/131405698)       | 改进 NMS  |
| YOLOv5         | 👉[原创改进损失函数 Repulsion](https://blog.csdn.net/qq_38668236/article/details/131141897)       | 损失函数  |
| YOLOv5 / YOLOv7         | 👉[即插即用｜新颖原创｜轻量化非对称多级压缩LADH检测头](https://blog.csdn.net/qq_38668236/article/details/131037532)    |  检测头   |
| YOLOv5 / YOLOv7         | 👉[CFNet：即插即用｜原创改进结构显著提升检测性能，小目标检测涨点必备](https://blog.csdn.net/qq_38668236/article/details/130884870)       | 原创    |
| YOLOv5 / YOLOv7         | 👉[独家首发最新EfficiCLNMS改进点](https://blog.csdn.net/qq_38668236/article/details/130773695)       | 改进 NMS    |
| YOLOv5 / YOLOv7         | 👉[原创全新 XIoU 损失函数](https://blog.csdn.net/qq_38668236/article/details/130215696)       | 损失函数    |
| YOLOv5 / YOLOv7         | 👉[改进最新结构CBiF、BiFB](https://blog.csdn.net/qq_38668236/article/details/130210761)       |  原创核心结构   |
| YOLOv5 / YOLOv7         | 👉[最新主干系列BiFormer](https://blog.csdn.net/qq_38668236/article/details/129742528)       | 主干网络    |
| YOLOv5 / YOLOv7         | 👉[即插即用｜最新检测头改进集合｜首发最新更新超多种高精度&轻量化解耦检测头](https://blog.csdn.net/qq_38668236/article/details/129560240)       | 主干网络    |
| YOLOv7         | 👉[AFPN目标检测的渐近特征金字塔网络](https://blog.csdn.net/qq_38668236/article/details/131623866)       | FPN结构    |
| YOLOv7         | 👉[原创改进损失函数 Repulsion](https://blog.csdn.net/qq_38668236/article/details/131051154)       | 损失函数  |
| YOLOv7         | 👉[最新主干FasterNet系列](https://blog.csdn.net/qq_38668236/article/details/129420305)       | 主干网络    |
| YOLOv7         | 👉[原创独家改进｜损失函数EfficiCIoU-Loss](https://blog.csdn.net/qq_38668236/article/details/129389860)       | 损失函数    |
| YOLOv5 / YOLOv7         | 👉[新颖特定任务检测头TSCODE](https://blog.csdn.net/qq_38668236/article/details/129448900)       | 检测头  |
| YOLOv5         | 👉[最新主干FasterNet系列](https://blog.csdn.net/qq_38668236/article/details/129419543)       | 主干网络    |


| 🏆模型 | 🚀改进内容     | 🎈创新点改进类型   |
| ------------ | ---------- | ---------- |
| YOLO系列       | 👉[数据集可视化｜改进模型的实验数据更丰富](https://blog.csdn.net/qq_38668236/article/details/129792757)       |  优化 写作内容 |
| YOLOv5 / YOLOv7         | 👉[改进之实验结果新增mAP75的值(一)：新增打印mAP75的值，便于YOLOv5系列模型对比实验获取更多精度数据，丰富实验数据](https://blog.csdn.net/qq_38668236/article/details/129336529)       |  优化 写作内容 |
| YOLOv5 / YOLOv7         | 👉[改进之实验结果打印F1 Score的值(二)：新增打印F1 Score的值，便于YOLOv5系列模型对比实验获取更多精度数据，丰富实验数据](https://blog.csdn.net/qq_38668236/article/details/129336553)       | 优化 写作内容  |
| YOLOv5 / YOLOv7         | 👉[训练结果完善results.png、results.csv打印的数据(三)｜全网首发原创制作，新增打印mAP75和F1的值，修改原始风格，丰富实验数据](https://blog.csdn.net/qq_38668236/article/details/129336901)       | 优化 写作内容    |
| YOLOv5 / YOLOv7         | 👉[打印热力图可视化：适用于自定义模型，丰富实验数据](https://blog.csdn.net/qq_38668236/article/details/129406571)       | 优化 写作内容    |
| YOLOv5 / YOLOv7         | 👉[输出COCO指标：输出自定义数据集中small、medium、large大中小目标的mAP值，适用于自定义数据集，精度基本对齐，丰富实验数据，便于对比](https://blog.csdn.net/qq_38668236/article/details/129407525)       | 优化 写作内容    |
| YOLOv5 / YOLOv7         | 👉[全网独家首发｜YOLOv7改进方式提升(代码二)，使得改进难度下降，将网络配置层数从104层极致压缩到24层，更清晰更方便更快的改进YOLOv7，完全对齐官方YOLOv7网络模型数据](https://blog.csdn.net/qq_38668236/article/details/129497465)       | 改进     |
| YOLOv5 / YOLOv7         | 👉[SCI期刊写作必备｜手把手绘制目标检测领域YOLO论文常见的性能对比折线图，一键生成YOLOv7等主流论文同款图表，包含多种不同功能风格对比图表](https://blog.csdn.net/qq_38668236/article/details/129348869)       | 优化 写作内容    |
| YOLOv5 / YOLOv7         | 👉[原创最新｜SCI写作必备（一）绘制YOLOv7论文同款性能对比图-Python：包含多种不同功能风格图表｜包括mAP、Params、FPS等对比图表（YOLOv6/YOLOv7同款）](https://blog.csdn.net/qq_38668236/article/details/129401579)       | 优化 写作内容    |
|    改进   | 👉[更新中](https://blog.csdn.net/qq_38668236?type=blog)       | 改进  |
#### 二、芒果改进YOLO进阶指南（推荐🌟🌟🌟🌟🌟）
专栏地址：[独家全网首发专栏《芒果改进YOLO进阶指南》](https://blog.csdn.net/qq_38668236/category_12078347.html)

专栏内容目录一览
| 🏆模型 | 🚀改进内容     | 🎈创新点改进类型   |
| ------------ | ---------- | ---------- |
| YOLOv8      | 👉[设计 EffQAFPN 结构](https://yoloair.blog.csdn.net/article/details/131095595)       | 原创FPN结构  |
| YOLOv8      | 👉[改进EfficientRep结构](https://yoloair.blog.csdn.net/article/details/131095634)       | 原创主干结构  |
| YOLOv8      | 👉[改进CReToNeXt 结构](https://yoloair.blog.csdn.net/article/details/131096563)       | 改进结构  |
| YOLOv8      | 👉[全网首发最新 MobileViTv3 系列最强改进版本](https://yoloair.blog.csdn.net/article/details/131077642)       | 改进核心结构  |
| YOLOv8      | 👉[全网首发最新苹果续作加强版 MobileViTv2结构](https://yoloair.blog.csdn.net/article/details/131077545)       | 改进核心结构  |
| YOLOv8      | 👉[最新原创 ConvNeXtv2 升级版](https://yoloair.blog.csdn.net/article/details/131077764)       | 改进核心结构  |
| YOLOv8      | 👉[原创结合Conv2Formers改进结构](https://yoloair.blog.csdn.net/article/details/128764813)       | 改进核心结构  |
| YOLOv8      | 👉[FocalLoss结合变种IoU套装：包含Focal-EIoU｜Focal-SIoU｜Focal-CIoU、GIoU等](https://yoloair.blog.csdn.net/article/details/131003306)       | 损失函数  |
| YOLOv8      | 👉[改进损失函数Wise-IoU](https://yoloair.blog.csdn.net/article/details/131002879)       | 损失函数  |
| YOLOv8      | 👉[最新原创提出改进 QARepNeXt 结构](https://yoloair.blog.csdn.net/article/details/130743143)       | 原创核心结构  |
| YOLOv8      | 👉[首发结合 RepLKNet 构建 最新 RepLKDeXt 结构](https://yoloair.blog.csdn.net/article/details/130739511)       | 原创核心结构  |
| YOLOv8      | 👉[芒果YOLO专栏的YOLOv8的Baseline改进：打造更方便版本NEW YOLOv8](https://yoloair.blog.csdn.net/article/details/130626256)       | Baseline改进  |
| YOLOv8      | 👉[改进损失函数WDLoss](https://yoloair.blog.csdn.net/article/details/129792201)       | 损失函数  |
| YOLOv5 / YOLOv7      | 👉[全网首发Dense设计核心最新提出DenseOne密集网络](https://blog.csdn.net/qq_38668236/article/details/127596484)       | 原创 核心 结构  |
| YOLOv5 / YOLOv7      | 👉[手把手最新结合多种类Loss，包括PolyLoss / VarifocalLoss / GeneralizedFLoss / QualityFLoss / DFL等](https://blog.csdn.net/qq_38668236/article/details/127646438)       | 原创 核心 改进  |
| YOLOv5 / YOLOv7      | 👉[手把手最新结合多种类Loss，包括PolyLoss / VarifocalLoss / GeneralizedFLoss / QualityFLoss / DFL等](https://blog.csdn.net/qq_38668236/article/details/127646438)       | 原创 核心 改进  |
| YOLOv5 / YOLOv7      | 👉[首发最新改进一种强大性能的全新架构(顶会2022), 该架构精度超越TPH-YOLOv5](https://blog.csdn.net/qq_38668236/article/details/127712219)       | 原创核心结构  |
| YOLOv7      | 👉[首发改进结合BiFPN结构的特征融合网络](https://blog.csdn.net/qq_38668236/article/details/129266990)       | 改进FPN网络  |
| YOLOv7      | 👉[SIoU等结合FocalLoss应用：组成Focal-EIoU｜Focal-SIoU｜Focal-CIoU｜Focal-GIoU、DIoU等改进点](https://blog.csdn.net/qq_38668236/article/details/129103425)       | 损失函数  |
| YOLOv7      | 👉[改进用于小目标检测的归一化高斯 Wasserstein Distance Loss](https://blog.csdn.net/qq_38668236/article/details/129031115)       | 损失函数  |
| YOLOv7      | 👉[原创高效 RepFPN 结构](https://blog.csdn.net/qq_38668236/article/details/128967891)       | 原创 核心网络结构  |
| YOLOv7      | 👉[原创结合 Conv2Former 改进结构](https://blog.csdn.net/qq_38668236/article/details/128764339)       | 改进主干网络  |
| YOLOv7     | 👉[全网首发最新基于TOOD标签分配策略改进](https://blog.csdn.net/qq_38668236/article/details/127719113)       | 标签分配改进  |
| YOLOv7      | 👉[最新Wise-IoU损失函数](https://blog.csdn.net/qq_38668236/article/details/128847557)       | 损失函数  |
| YOLOv7     | 👉[最新提出改进 CReToNeXt 结构](https://blog.csdn.net/qq_38668236/article/details/128276638)       | 原创核心结构  |
| YOLOv7     | 👉[最新原创RepGhostNeXt结构](https://blog.csdn.net/qq_38668236/article/details/128243760)       | 改进主干网络  |
| YOLOv7     | 👉[首发最新原创 ConXBv2 升级版结构](https://blog.csdn.net/qq_38668236/article/details/128546293)       | 改进主干网络  |
| YOLOv7     | 👉[首发结合最新 QARepVGG 升级Rep结构](https://blog.csdn.net/qq_38668236/article/details/128623889)       | 原创核心结构  |
| YOLOv7     | 👉[GhostNetV2 架构](https://blog.csdn.net/qq_38668236/article/details/127909276)       | 改进主干网络  |
| YOLOv7     | 👉[首发改进特征融合网络BiFPN结构](https://blog.csdn.net/qq_38668236/article/details/127937212)       | 改进FPN网络  |
| YOLOv5      | 👉[FocalLoss结合变种IoU套装：包含Focal-EIoU｜Focal-SIoU｜Focal-CIoU｜Focal-GIoU、DIoU等](https://blog.csdn.net/qq_38668236/article/details/129099926)       | 损失函数  |
| YOLOv5      | 👉[用于微小目标检测的Normalized Gaussian Wasserstein Distance，小目标高效涨点](https://blog.csdn.net/qq_38668236/article/details/129032130)       | 损失函数  |
| YOLOv5      | 👉[原创改进 EfficientRep 结构](https://blog.csdn.net/qq_38668236/article/details/128968578)       | 核心网络结构  |
| YOLOv5      | 👉[最新Wise-IoU损失函数](https://blog.csdn.net/qq_38668236/article/details/128846425)       | 损失函数  |
| YOLOv5     | 👉[首发最新改进广义焦点损失Generalized Focal Loss](链接)       | 改进  |
| YOLOv5      | 👉[最新原创改进提出 v5-CReToNeXt 结构](https://blog.csdn.net/qq_38668236/article/details/128276317)       | 核心网络结构  |
| YOLOv5      | 👉[原创结合 Conv2Formers 改进结构](https://blog.csdn.net/qq_38668236/article/details/128764813)       | 改进主干网络  |
| YOLOv5      | 👉[首发最新基于GFL损失函数](https://blog.csdn.net/qq_38668236/article/details/128701700)       | 损失函数  |
| YOLOv5      | 👉[最新原创提出改进 QARepNeXt 结构](https://blog.csdn.net/qq_38668236/article/details/128623862)       | 原创核心结构  |
| YOLOv5      | 👉[全网最新原创 ConXBv2 升级版模型](https://blog.csdn.net/qq_38668236/article/details/128541186)       | 改进  |
| YOLOv5      | 👉[GhostNetV2 架构](https://blog.csdn.net/qq_38668236/article/details/127909155)       | 改进主干网络  |
| YOLOv5      | 👉[最新原创打造RepGhostNeXt结构](https://blog.csdn.net/qq_38668236/article/details/127999410)       | 原创核心结构  |
| YOLOv5      | 👉[全网首发最新 MobileViTv3 系列最强版本（三）](https://blog.csdn.net/qq_38668236/article/details/127107758)       | 原创核心网络  |
| YOLOv5      | 👉[全网首发最新苹果续作加强版 MobileViTv2 结构](https://blog.csdn.net/qq_38668236/article/details/127107723)       | 原创核心网络  |
| YOLOv5      | 👉[最新结合 ICLR2022 顶会 轻量通用的 MobileViT](https://blog.csdn.net/qq_38668236/article/details/127107692)       | 原创核心网络  |
| YOLOv7     | 👉[全网首发最新 MobileViTv3 系列最强版本](https://blog.csdn.net/qq_38668236/article/details/127810577)       | 原创核心结构  |
| YOLOv7     | 👉[全网首发最新苹果续作加强版 MobileViTv2 结构](https://blog.csdn.net/qq_38668236/article/details/127810052)       | 原创核心结构  |
| YOLOv7     | 👉[首发最新结合 ICLR2022 顶会轻量通用的 MobileViT 结构](https://blog.csdn.net/qq_38668236/article/details/127809514)       | 原创核心结构  |
| YOLOv7     | 👉[首发最新改进一种强大性能的全新架构(顶会2022)](https://blog.csdn.net/qq_38668236/article/details/127712219)       | 原创核心结构  |
| 改进      | 👉[更新中](https://blog.csdn.net/qq_38668236?type=blog)       | 改进  |

-------
#### 三、目标检测YOLO改进指南（推荐🌟🌟🌟🌟🌟）
专栏地址：[独家全网首发专栏《目标检测YOLO改进指南》](https://blog.csdn.net/qq_38668236/article/details/127107802)

专栏内容目录一览
| 🏆模型 | 🚀改进内容     | 🎈创新点改进类型   |
| ------------ | ---------- | ---------- |
| YOLOv7      | 👉[CSDN独家全网首发专栏《目标检测YOLO改进指南》](https://blog.csdn.net/qq_38668236/article/details/127107802)       | 专栏目录🥭📖  |
| YOLOv7      | 👉[最新结合即插即用CA(Coordinate attention) 注意力机制](https://blog.csdn.net/qq_38668236/article/details/127716140)       | 注意力机制(试读)  |
| YOLOv7      | 👉[首发最新结合Global Context Modeling结构](https://blog.csdn.net/qq_38668236/article/details/127656455)       | 改进核心结构  |
| YOLOv7      | 👉[首发最新结合多种X-Transformer结构新增小目标检测层](https://blog.csdn.net/qq_38668236/article/details/127523696)       | 检测头  |
| YOLOv7      | 👉[结合Adaptively Spatial Feature Fusion自适应空间特征融合结构](https://blog.csdn.net/qq_38668236/article/details/127455467)       | 改进FPN结构  |
| YOLOv7      | 👉[首发结合最新CSPNeXt主干结构](https://blog.csdn.net/qq_38668236/article/details/127314542)       | 改进原创结构  |
| YOLOv7      | 👉[最新结合DO-DConv卷积、Slim范式提高性能涨点](https://blog.csdn.net/qq_38668236/article/details/127297016)       | 改进基础结构  |
| YOLOv7      | 👉[最新即插即用的动态卷积ODConv](https://blog.csdn.net/qq_38668236/article/details/127097170)       | 改进基础结构  |
| YOLOv7      | 👉[首发结合最新Centralized Feature Pyramid集中特征金字塔](https://blog.csdn.net/qq_38668236/article/details/127217449)       | 改进核心结构  |
| YOLOv7      | 👉[首发结合 RepLKNet 构建 最新 RepLKDeXt 结构](https://blog.csdn.net/qq_38668236/article/details/127196758)       | 改进原创结构  |
| YOLOv7      | 👉[最新HorNet结合YOLOv7应用！新增 HorBc结构](https://blog.csdn.net/qq_38668236/article/details/126626414)       | 改进原创结构  |
| YOLOv7      | 👉[ConvNeXt结合YOLOv7基于ConvNeXt结构 构建 CNeB 模块](https://blog.csdn.net/qq_38668236/article/details/126727055)       | 原创核心网络  |
| YOLOv5      | 👉[首发结合最新Extended efficient Layer Aggregation Networks结构](https://blog.csdn.net/qq_38668236/article/details/127273496)       | 改进核心结构  |
| YOLOv5      | 👉[最新MobileOne结构](https://blog.csdn.net/qq_38668236/article/details/126157859)       | 改进核心结构  |
| YOLOv5      | 👉[ACmix结构,自注意力和卷积集成](https://blog.csdn.net/qq_38668236/article/details/126302599)       | 改进核心结构  |
| YOLOv5      | 👉[最新HorNet结合YOLO应用首发](https://blog.csdn.net/qq_38668236/article/details/126410711)       | 改进 核心结构  |
| 改进      | 👉[最新结合用于小目标的新CNN卷积构建块](https://blog.csdn.net/qq_38668236/article/details/127428204)       | 改进 核心结构  |
| 改进      | 👉[增加Swin-Transformer小目标检测头](https://blog.csdn.net/qq_38668236/article/details/127520592)       | 检测头  |
| 改进      | 👉[最新HorNet结合YOLOv7应用](https://blog.csdn.net/qq_38668236/article/details/126626414)       | 改进 核心结构  |
| 改进      | 👉[更新中](https://blog.csdn.net/qq_38668236?type=blog)       | 改进  |

#### 四、芒果YOLO轻量化网络改进（推荐🌟🌟🌟🌟🌟）
专栏地址：[独家全网首发专栏《芒果YOLO轻量化网络改进》](https://blog.csdn.net/qq_38668236/category_12297451.html)

专栏内容目录一览
| 🏆模型 | 🚀改进内容     | 🎈创新点改进类型   |
| ------------ | ---------- | ---------- |
| YOLO系列      | 👉[独家全网首发专栏《芒果YOLO轻量化网络改进》](https://blog.csdn.net/qq_38668236/category_12297451.html)       | 专栏目录🥭📖  |
| YOLOv7、v7Tiny      | 👉[MobileNetV3结构](https://yoloair.blog.csdn.net/article/details/130454794)       | 改进主干网络  |
| YOLOv7、v7Tiny      | 👉[ShuffleNet V2主干](https://yoloair.blog.csdn.net/article/details/130455144)       | 改进主干网络  |
| YOLOv7、v7Tiny      | 👉[GhostNet主干](https://yoloair.blog.csdn.net/article/details/130455227)       | 改进主干网络  |
| YOLOv7-Tiny      | 👉[轻量级PP-LCNet主干](https://yoloair.blog.csdn.net/article/details/129203910)       | 改进主干网络  |
| YOLOv7、v7Tiny      | 👉[PicoDet 主干](https://yoloair.blog.csdn.net/article/details/130457067)       | 改进主干网络  |
| YOLOv7      | 👉[测试](链接)       | 改进主干网络  |
| YOLOv5      | 👉[改进PicoDet主干系列](https://yoloair.blog.csdn.net/article/details/129192599)       | 改进主干网络  |
| YOLOv5      | 👉[MobileNetV3结构](https://yoloair.blog.csdn.net/article/details/128098670)       | 改进主干网络  |
| YOLOv5      | 👉[测试](链接)       | 改进  |
| YOLOv8      | 👉[MobileNetV3主干](https://yoloair.blog.csdn.net/article/details/130466885)       | 改进主干网络  |
| YOLOv8      | 👉[改进ShuffleNet V2主干系列](https://yoloair.blog.csdn.net/article/details/130474467)       | 改进主干网络  |
| YOLOv8      | 👉[轻量级PP-LCNet主干](https://yoloair.blog.csdn.net/article/details/130511666)       | 改进主干网络  |
| YOLOv8      | 👉[改进 PicoDet 主干系列](https://yoloair.blog.csdn.net/article/details/130955072)       | 改进主干网络  |
| YOLOv5、YOLOv7   | 👉[原创改进Soft-NMS,Soft-CIoUNMS,Soft-SIoUNMS,Soft-DIoUNMS,Soft-EIoUNMS,Soft-GIoUNMS](https://yoloair.blog.csdn.net/article/details/126245080)       | 改进NMS  |
| YOLOv5、YOLOv7  | 👉[原创改进创新点 DIoU-NMS,SIoU-NMS,EIoU-NMS,CIoU-NMS,GIoU-NMS](https://yoloair.blog.csdn.net/article/details/126243834)       | 改进NMS  |
| 改进      | 👉[更新中](https://blog.csdn.net/qq_38668236?type=blog)       | 改进  |


#### 五、剑指YOLOv8原创改进（推荐🌟🌟🌟🌟🌟）
专栏地址：[独家全网首发专栏《剑指YOLOv8原创改进》](https://blog.csdn.net/qq_38668236/category_12355905.html)

专栏内容目录一览
| 🏆模型 | 🚀改进内容     | 🎈创新点改进类型   |
| ------------ | ---------- | ---------- |
| YOLO系列      | 👉[独家全网首发专栏《剑指YOLOv8原创改进》](https://blog.csdn.net/qq_38668236/category_12355905.html)       | 专栏目录🥭📖  |
| YOLOv8      | 👉[改进FocalLoss损失函数](https://yoloair.blog.csdn.net/article/details/131342423)       | 损失函数  |
| YOLOv8      | 👉[改进QualityFocal损失函数](https://yoloair.blog.csdn.net/article/details/131343530)       | 损失函数  |
| YOLOv8      | 👉[改进VariFocalNet损失函数](https://yoloair.blog.csdn.net/article/details/131342159)       | 损失函数  |
| YOLOv8      | 👉[改进PolyLoss损失函数](https://yoloair.blog.csdn.net/article/details/131343288)       | 损失函数  |
| YOLOv8      | 👉[即插即用｜原创改进ShareSepHead新颖检测头升级版](https://yoloair.blog.csdn.net/article/details/131504115)       | 检测头  |
| YOLOv8      | 👉[NanoDet动态标签分配策略](https://yoloair.blog.csdn.net/article/details/131564129)       | 标签分配策略  |
| YOLOv8      | 👉[改进最新MPDIoU损失函数](https://yoloair.blog.csdn.net/article/details/131915399)       | 损失函数  |
| YOLOv8      | 👉[改进ATSS标签分配策略](https://yoloair.blog.csdn.net/article/details/132052000)       | 标签分配策略  |
| YOLOv8      | 👉[改进主干EfficientNet模型](https://yoloair.blog.csdn.net/article/details/131749510)       | 主干网络  |
| YOLOv8      | 👉[改进主干EfficientNetV2升级版](https://yoloair.blog.csdn.net/article/details/131749963)       | 改进主干网络  |
| YOLOv8      | 👉[改进最新EMO结构](https://yoloair.blog.csdn.net/article/details/131874169)       | 改进主干网络  |
| YOLOv8      | 👉[最新ICCV2023顶会LSKNet](https://yoloair.blog.csdn.net/article/details/131885265)       | 改进主干网络  |
| YOLOv8      | 👉[]()       | 更新中  |

#### 六、剑指YOLOv7原创改进（推荐🌟🌟🌟🌟🌟）
专栏地址：[独家全网首发专栏《剑指YOLOv7原创改进》](https://blog.csdn.net/qq_38668236/category_12376115.html)

专栏内容目录一览
| 🏆模型 | 🚀改进内容     | 🎈创新点改进类型   |
| ------------ | ---------- | ---------- |
| YOLO系列      | 👉[独家全网首发专栏《剑指YOLOv7原创改进》](https://blog.csdn.net/qq_38668236/category_12376115.html)       | 专栏目录🥭📖  |
| YOLOv7      | 👉[改进主干EfficientNet模型](https://yoloair.blog.csdn.net/article/details/131756586)       | 主干网络  |
| YOLOv7      | 👉[改进主干EfficientNetV2升级版](https://yoloair.blog.csdn.net/article/details/131756653)       | 主干网络  |
| YOLOv7      | 👉[使用NanoDet动态标签分配策略](https://yoloair.blog.csdn.net/article/details/131756460)       | 标签分配策略  |
| YOLOv7      | 👉[原创改进EMO](https://yoloair.blog.csdn.net/article/details/131872362)       | 主干网络  |
| YOLOv7      | 👉[最新ICCV2023顶会LSKNet](https://yoloair.blog.csdn.net/article/details/131885212)       | 主干网络  |
| YOLOv7      | 👉[改进最新MPDIoU损失函数](https://yoloair.blog.csdn.net/article/details/131915360)       | 损失函数  |
| YOLOv7      | 👉[改进ATSS标签分配策略v1](https://yoloair.blog.csdn.net/article/details/131915360)       | 标签分配策略  |
| YOLOv7      | 👉[]()       | 更新中  |

#### 七、剑指YOLOv5原创改进（推荐🌟🌟🌟🌟🌟）
专栏地址：[独家全网首发专栏《剑指YOLOv5原创改进》](https://blog.csdn.net/qq_38668236/category_12372497.html)

专栏内容目录一览
| 🏆模型 | 🚀改进内容     | 🎈创新点改进类型   |
| ------------ | ---------- | ---------- |
| YOLO系列      | 👉[独家全网首发专栏《剑指YOLOv5原创改进》](https://blog.csdn.net/qq_38668236/category_12372497.html)       | 专栏目录🥭📖  |
| YOLOv5      | 👉[改进主干EfficientNet模型](https://yoloair.blog.csdn.net/article/details/131904872)       | 主干网络  |
| YOLOv5      | 👉[改进主干EfficientNetV2升级版](https://yoloair.blog.csdn.net/article/details/131904915)       | 主干网络  |
| YOLOv5      | 👉[原创改进EMO](https://yoloair.blog.csdn.net/article/details/131874127)       | 主干网络  |
| YOLOv5      | 👉[最新ICCV2023顶会LSKNet](https://yoloair.blog.csdn.net/article/details/131884958)       | 主干网络  |
| YOLOv5      | 👉[改进最新MPDIoU损失函数](https://yoloair.blog.csdn.net/article/details/131915213)       | 损失函数  |
| YOLOv5      | 👉[改进ATSS标签分配策略v1](https://yoloair.blog.csdn.net/article/details/132032379)       | 标签分配策略  |
| YOLOv5      | 👉[]()       | 更新中  |
#### 八、其他免费专栏改进系列（CSDN芒果汁没有芒果 首发）
（内容均为`CSDN芒果汁没有芒果`首发）

专栏内容目录一览
| 🏆模型 | 🚀改进内容     | 🎈创新点改进类型   |
| ------------ | ---------- | ---------- |
| YOLO      | 👉[1.YOLO超全注意力机制汇总S2A, SE,SimAM, SKA,ShA, SOCA, CA, CBAM, CrissCrossA, NAM, GAM等](https://blog.csdn.net/qq_38668236/article/details/126086716)       | 注意力机制  |
| YOLOv7      | 👉[最新结合BoTNet Transformer结构](https://blog.csdn.net/qq_38668236/article/details/127403731)       | 主干网络  |
| YOLOv7      | 👉[首发结合CotNet Transformer结构](https://blog.csdn.net/qq_38668236/article/details/127403575)       | 主干网络  |
| YOLOv7      | 👉[结合 Swin Transformer V2结构](https://blog.csdn.net/qq_38668236/article/details/126735304)       | 主干网络  |
| YOLOv7      | 👉[添加CBAM注意力机制](https://blog.csdn.net/qq_38668236/article/details/126652075)       | 注意力机制  |
| YOLOv7      | 👉[ShuffleAttention注意力机制](https://blog.csdn.net/qq_38668236/article/details/126621483)       | 注意力机制  |
| YOLOv5      | 👉[改进](https)       | 主干网络  |
| YOLOv5      | 👉[改进](https)       | 主干网络  |
| YOLOv7      | 👉[RepVGG模型结构](https://blog.csdn.net/qq_38668236/article/details/126715391)       | 主干网络  |
| YOLOv5      | 👉[简又强大的RepVGG 重参数化模型结构](https://blog.csdn.net/qq_38668236/article/details/126735476)       | 主干网络  |
| YOLOv5      | 👉[结合 Swin Transformer V2结构](https://blog.csdn.net/qq_38668236/article/details/126735107)       | 主干网络  |
| YOLOv5      | 👉[改进](https)       | 主干网络  |
| YOLOv5      | 👉[添加GAMAttention注意力机制](https://blog.csdn.net/qq_38668236/article/details/126504421)       | 注意力机制  |
| YOLOv5      | 👉[SimAM注意力机制](https://blog.csdn.net/qq_38668236/article/details/126695253)       | 注意力机制  |
| YOLOv5      | 👉[BoTNet Transformer结构](https://blog.csdn.net/qq_38668236/article/details/126333061)       | 核心结构  |
| YOLOv5      | 👉[CotNet Transformer结构](https://blog.csdn.net/qq_38668236/article/details/126226726)       | 核心结构  |
| YOLOv5      | 👉[Swin Transformer结构](https://blog.csdn.net/qq_38668236/article/details/126122888)       | 核心结构  |
| YOLOv5      | 👉[多种注意力机制修改](https://blog.csdn.net/qq_38668236/article/details/126086716)       | 注意力机制  |
| YOLOv5      | 👉[ShuffleAttention注意力机制](https://blog.csdn.net/qq_38668236/article/details/126498783)       | 注意力机制  |
| YOLOv5      | 👉[CrissCrossAttention注意力机制](https://blog.csdn.net/qq_38668236/article/details/126503278)       | 注意力机制  |
| YOLOv5      | 👉[S2-MLPv2注意力机制](https://blog.csdn.net/qq_38668236/article/details/126503447)       | 注意力机制  |
| YOLOv5      | 👉[SimAM注意力机制](https://blog.csdn.net/qq_38668236/article/details/126503550)       | 注意力机制  |
| YOLOv5      | 👉[SKAttention注意力机制](https://blog.csdn.net/qq_38668236/article/details/126503616)       | 注意力机制  |
| YOLOv5      | 👉[NAMAttention注意力机制](https://blog.csdn.net/qq_38668236/article/details/126503665)       | 注意力机制  |
| YOLOv5      | 👉[SOCA注意力机制](https://blog.csdn.net/qq_38668236/article/details/126503809)       | 注意力机制  |
| YOLOv5      | 👉[CBAM注意力机制](https://blog.csdn.net/qq_38668236/article/details/126503939)       | 注意力机制  |
| YOLOv5      | 👉[SEAttention注意力机制](https://blog.csdn.net/qq_38668236/article/details/126504116)       | 注意力机制  |
| YOLOv5      | 👉[更新中](https)       | 注意力机制  |