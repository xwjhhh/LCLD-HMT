# WM10 论文补充实验

旧的 TERM25_B00 结果表已经退役，不再作为当前实验记录。此目录只保留可复用的实验代码和任务定义；新的实验记录从 [首次上传目录](../experiments/20261229_residual_transfer/README.md) 开始，未运行前不填写任何通过率。

| 从这里开始 | 用途 |
|---|---|
| [进度清单](TASKS.md) | 对照历史勾选和新实验进度，区分待核查、待评测、待训练 |
| [文件找回清单](RECOVERY.md) · [逐文件路径与哈希](snapshot/checkpoints.csv) | 原服务器路径、优先级、校验与导入方法 |
| [实验定义](PROTOCOL.md) | 四组对照、额外对照、敏感性、鲁棒性、零样本和统计口径 |
| [服务器旧脚本审计](SCRIPT_AUDIT.md) | 下载的 `script` 中哪些是运行记录，原队列有哪些错误和新脚本补了什么 |
| [Colab L4 指南](COLAB.md) | GitHub 克隆、Drive 资产布局和第一个单任务 |
| [自检结果](VALIDATION.md) | 本地通过的测试和仍未做的真实 GPU 验证 |
| [配对统计](tables/paired.csv) | 旧结果表已移除；新方法的数值结果须在独立复评后追加 |
| [外部方法](external/README.md) | 官方程序、自有策略适配、待补的 40 段基线 |
| [可编辑顺序](queue.txt) · [任务目录](tables/catalog.csv) | queue.txt 每行一个任务 ID。tasks.jsonl 是由 protocol.py 导出的只读索引 |

## 当前状态

旧队列的结果收据已从当前公开记录中移除。仓库不宣称任何新方法的通过率；只有完成独立训练、评测和哈希核验后，才可向首次上传目录的 `RESULTS.csv` 写入数值。

旧脚本依赖服务器上的独立运行目录、训练和评测程序，只复制 `script` 无法独立复现。旧激活脚本还会按保存的 PID 停进程，去重检查的 ID 与暂存清单不一致。保留整个原文件夹作记录，不要把它和本包同时启动。

## 建议执行顺序

1. 先按 [首次上传记录](../experiments/20261229_residual_transfer/README.md) 固定新方法、对照和评测器版本，不复用旧结果数字。
2. 先完成接口层训练和同预算对照，再单独做交还损失阶段。任何阶段都要保留独立运行收据。
3. 只有统一评测和哈希核验都完成后，才向新目录的 `RESULTS.csv` 写入数值。
4. 旧队列和旧检查点仅供代码审计，不作为新方法的输入或基线收据。

## 本地查看与自检

把 `wm10_supplement` 和 `wm10_paper_only` 并排放置。两个 ZIP 都要解压。工作目录为 `wm10_supplement`。预览和表格生成只需 Python 3.11 或 3.12，Windows 中文控制台可加 `-X utf8`。

```sh
python -B run.py
python -B run.py --queue queue.txt
python -B run.py --phase zero
python -B collect.py
python -B selftest.py
python -B selftest.py --cpu
python -B report.py
python -B run.py --refresh
```

`--check` 验证选定任务的文件，缺失时停止。`--cpu` 需要 PyTorch。`report.py` 重建 tables 下的结果表，缺失结果不会填成 0。`inventory.py` 重新导出索引和勾选清单，保留手改的 queue.txt。

## Linux 运行入口

采用论文包中的 Python 环境与依赖，参见兄弟目录 `wm10_paper_only/environment`。本包没有自动安装程序。可分别设置 WM10_PAPER、WM10_DATA、WM10_WEIGHTS、WM10_OUT，默认指向相邻论文包、论文包 data、本目录 inputs 和本目录 runs。所有路径均可使用绝对路径。下列命令只预览或检查文件。

```sh
python -B run.py --id ZERO_RISK_MLP_s1
python -B run.py --id ROB_RT01_s1_clean
python -B run.py --phase screen
python -B run.py --phase seeds
python -B run.py --queue queue.txt
```

正式执行时将 `--check` 去掉，在选定的一条命令末尾加 `--execute`。不要把 `--phase core` 当成无条件启动命令，该组包括两条待核查记录。启动时读取一次 queue.txt，按顺序运行，遇到错误停止。更新队列后下次启动生效。每个任务结束或报错时刷新 TASKS.md。已完成且结果哈希一致的任务跳过。存在未完成目录时拒绝覆写，可用新的 WM10_OUT 进行独立复查。保留旧结果时注意同一轮汇总只读一个 WM10_OUT。

默认通过 nvidia-smi 检查物理 GPU 1。Colab 单卡可以显式设置 `WM10_GPU_INDEX=0`。脚本读取所选 GPU 的 UUID，只把这个 UUID 传给子进程，进程中的 `cuda:0` 指这张可见卡。若已有 CUDA_VISIBLE_DEVICES 与它冲突则退出。单用户文件锁只协调本包。所选 GPU 有计算进程、空闲显存不足 18000 MiB、利用率高于 10%、温度达到 75°C、可用主存低于 16 GiB 或输出盘空闲低于 10 GiB 时拒绝启动新阶段。阈值是本次保守设置。启动前检查和限线程无法排除内核 Oops、驱动错误、运行中资源增长或他人随后启动的任务。不会停止其他进程或重启服务器。

## 本次验证范围

完成源码编译、任务和输入索引核对、旧收据复算、CPU 合成测试及预览。BeyondMimic 的分段采样入口对固定上游源码做过本地编译预检和合成边界测试。尚未在目标 Linux、GPU、真实权重或外部环境端到端验证。首轮建议只选一个任务。官方程序与外部方法需要各自独立的依赖和资产。没有下载动作集或模型权重，也没有填入未实测的外部成绩。
