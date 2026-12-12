# WorkBuddy 备注 · FF7EC 复活项目

Fork 日期：2026-12-12 ｜ 上游：zethra0/FF7EC-JSON-Cryptor

## 为什么 fork
2026-01-05。FF7EC 本地化 JSON 加密/打包工具。

## 用途
对照我方 `tools/ff7ec_localize.py`（seed/apply → GZIP/AES 回灌到 LocalizeText/Zh/）与 `ff7ec_unpack.py repack`。我方 repack 已 round-trip 验证通过、331 条种子正确回灌，此 fork 作格式交叉验证。

⚠️ 无 license 字段 → 仅作参考。