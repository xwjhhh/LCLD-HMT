# 首次上传：部位残差传输

本目录是重新设计方法的 GitHub 首次记录，记录 ID 为 `residual-transfer-20261229`。

## 状态

- 首次上传：是
- 上传序号：1
- 方法状态：设计已冻结，尚未训练或评测
- 结果状态：`not_run`
- 旧的 TERM25_B00、峰值惩罚、分部位编码和完整方法数字不迁移到本目录

没有运行结果时，`RESULTS.csv` 只保留字段定义，不填通过数、通过率或均值。任何后续结果都必须来自同一版本方法、同一评测器和新的运行收据。

## 文件

- [METHOD.md](METHOD.md)：部位残差传输方法设计
- [EVALUATION.md](EVALUATION.md)：同预算对照、指标和停止条件
- [RESULTS.csv](RESULTS.csv)：空的结果表结构
- [MANIFEST.json](MANIFEST.json)：首次上传和来源校验信息

本目录不上传权重、动作数据、运行日志或生成的二进制文件。
