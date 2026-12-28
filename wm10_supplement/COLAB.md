# Colab L4 使用

## 仓库与文件边界

补充脚本位于 [公开 GitHub 仓库](https://github.com/xwjhhh/Learning-to-Correct-Local-Deviations-in-Humanoid-Motion-Tracking/tree/main/wm10_supplement)。这个仓库不包含论文 TeX、训练权重或动作数据。colab_setup.ipynb 会从 Google Drive 读取论文运行包和实验资产。

## 先准备 Drive 文件

本页和 `colab_setup.ipynb` 保留的是旧 WM10 运行入口，仅供代码审计；它们不是新方法的运行记录，也不会把旧结果写入首次上传目录。

在 Colab 的 Google Drive 中建立 MyDrive/wm10_assets/。

- 放入 wm10_paper_only.zip。它解压后应包含 wm10_paper_only/runtimes/B00/pyproject.toml 和论文评测脚本。
- data/ 中放置 g1_description/g1_29dof.xml 及其 URDF 或 mesh 资源，并放入 lafan1_g1/ 中 40 段论文动作。路径由 WM10_DATA 指向 data/。
- 若要审计旧权重，在 inputs/main/ 和 inputs/followup/ 中按 [检查点表](snapshot/checkpoints.csv) 的相对路径放入哈希匹配文件。旧权重不属于新方法的输入。

目前桌面下载包没有这些动作数据和模型权重。因此只 clone GitHub 还不能开始 GPU 训练。

## 旧入口说明

1. 旧 Notebook 仅用于检查依赖和运行器，不要用它生成新方法结果。
2. 新方法的训练入口、运行收据和评测结果必须单独归档到 [首次上传目录](../experiments/20261229_residual_transfer/README.md)。
3. 只有统一评测、哈希校验和人工审查完成后，才把结果写入 `RESULTS.csv`。

不要将整个 queue 文件一次传给执行入口。Colab 免费/付费运行时会回收实例，先完成一个种子并保存结果。

## 依赖

Notebook 使用论文包 runtimes/B00 中的锁文件，通过 uv sync --frozen 创建独立环境。当前 Colab 的 Python 和 NVIDIA 驱动必须支持锁文件中的 Linux x86_64、Torch 2.9.0 CUDA 12.8、Warp 1.16.0 与 mjlab 依赖。若依赖安装失败，先保留错误日志，不要跳过版本锁继续训练。
