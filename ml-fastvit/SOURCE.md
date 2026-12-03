# ml-fastvit — 来源与导入状态

**当前状态：已导入实际源码快照。**

- 原仓库：https://github.com/apple-aiml-research/ml-fastvit
- 核查日期：2026-12-03
- 论文编号：I23-1507
- 研究方向：冠层图、叶面斑块
- 许可：Apple software license

## 许可说明

Original license expressly permits redistribution in source/binary form; retain full notice and disclaimer and do not imply Apple endorsement. This is a noncommercial research reference archive; all upstream licenses and third-party notices remain applicable.

核查依据：

- https://github.com/apple-aiml-research/ml-fastvit/tree/441ad35437f14b3b13f37ac391726e096d4e0e72
- https://github.com/apple-aiml-research/ml-fastvit/blob/441ad35437f14b3b13f37ac391726e096d4e0e72/LICENSE

## 实际快照

- 上游分支：`main`
- 固定提交：`441ad35437f14b3b13f37ac391726e096d4e0e72`
- 导入范围：整个仓库的已跟踪文件。指定子目录时，同时保留根目录文件。
- 已复制上游文件：24；其中代码文件：11。
- 上游源码按字节保留；未运行其安装、训练或其他程序。
- 超过 20 MiB 的文件、Git LFS 指针及对象、子模块和指向项目外部的软链接不在本快照内。
- 逐文件 SHA、实际省略项及统计：[`导入记录`](../import-reports/iccv2023-results/ml-fastvit.json)。

## 原始输入清单（存档）

以下文字保留上传清单的原貌，其中“待下载”等历史描述不代表当前状态；以本页顶部及导入记录为准。

### 冠层图

I23-1507

FastViT: A Fast Hybrid Vision Transformer using Structural Reparameterization

- 作者实现。查看模型与导出入口，重点对照 RepMixer 重参数化前后的输出。 [作者仓库](https://github.com/apple-aiml-research/ml-fastvit)
- 查看 [README](https://github.com/apple-aiml-research/ml-fastvit/blob/main/README.md)、[train.py](https://github.com/apple-aiml-research/ml-fastvit/blob/main/train.py)、[export_model.py](https://github.com/apple-aiml-research/ml-fastvit/blob/main/export_model.py)、[models](https://github.com/apple-aiml-research/ml-fastvit/tree/main/models)。[仓库许可文件](https://github.com/apple-aiml-research/ml-fastvit/blob/main/LICENSE)。

### 叶面斑块

I23-1507

FastViT: A Fast Hybrid Vision Transformer using Structural Reparameterization

- 作者实现。查看模型与导出入口，重点对照 RepMixer 重参数化前后的输出。 [作者仓库](https://github.com/apple-aiml-research/ml-fastvit)
- 查看 [README](https://github.com/apple-aiml-research/ml-fastvit/blob/main/README.md)、[train.py](https://github.com/apple-aiml-research/ml-fastvit/blob/main/train.py)、[export_model.py](https://github.com/apple-aiml-research/ml-fastvit/blob/main/export_model.py)、[models](https://github.com/apple-aiml-research/ml-fastvit/tree/main/models)。[仓库许可文件](https://github.com/apple-aiml-research/ml-fastvit/blob/main/LICENSE)。
