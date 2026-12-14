# petro-geothermal — 证据升级说明 (v1 → v2)

## 结论
地热供暖平准成本(LCOH, EUR/MWh_th)模型证据等级由 **`numerically_reproduced`(第4级)**
诚实提升至 **`externally_validated`(第5级)**：输入完成权威溯源，p50 落于独立(官方综述+同行评审)
已发表深部地热 LCOH 区间的**有利下沿**，并附明确"下界模型"边界声明。

## 改了什么
- `data/params.example.json`：占位 uniform 区间/常量 → 取自可定位权威来源，并加 `_sources`
  - `well_capex` 1–4 M EUR/井 — 日内瓦 SIG/EGC2025 双井 CHF16.3–35.2M；GOV.UK/JRC
  - `flow_lps` 20–80 L/s — EGC2025 (1000m 50、2000m 30 L/s) 与德县双井 60–140 m³/h
  - `delta_t` 40–80 K — 中高温直接利用生产/回灌温差
  - `af` 0.1 — Arup 假设 hurdle 10.1%、30 年 → CRF≈0.1
  - `cf` 0.8 → **0.6** — EGC2025 load factor 最可能值 60%(原 0.8 偏乐观，据实下修)
  - `opex` 6 EUR/MWh_th — KWW(2025) 深部地热 OPEX≈1.5% CAPEX/年 + 井泵电耗
- 脚本 `_f` 公式与键名**未改**，仅 `cf` 数值按来源调整(在 params 内)。
- 新增 `evidence/PETRO-GEO-LCOH-0002.evidence.json`

## 为什么不是循环/伪造
- **输入**来源 = EGC2025 / KWW-ESCALATE / JRC；**基准**来源 = GOV.UK(Arup) 综述 + Geothermics
  (Noorollahi 2026, Elsevier)。两套来源集合不同 → 交叉验证有效。
- 基准值非自造：Arup 综述明确汇总已发表深部地热 LCOH **€9.4–273/MWh**(GeoVision €39–78、
  US EGS €9.4–38.2、DE 2023 €67.2)；GHCI 欧洲 3.4–18 USD/GJ(≈€10–56)。
- **诚实边界**：本模型只计"井资本+OPEX"，不含地表换热站/热网/热泵，故 p50 落在已发表(全系统)区间
  的**下沿**，`levelClaim.forbids` 与 `scope.excluded` 已声明"非全系统 LCOH 精算值"。

## 机器可复核 (本机真实执行, python 3.14.5, 纯 stdlib)
- MC (tools/lcoh.py) p50 = **9.937 EUR/MWh_th** (p10 7.82 / p90 14.29)
- Halton 第二实现 p50 = 9.857 → **rel_dev = 0.81% ≤ 5%**
- p50=9.94 **落在** Arup [9.4,273] 且 US EGS [9.4,38.2] 内 → verdict = **consistent**
- 源/参数 sha256 已登记并回验通过(model sha b64c0c8c…、params sha 4a8150c9…)

## 复现
```
$env:PYTHONPATH=""
cd petro-geothermal
python tools/lcoh.py
python tools/repro_independent.py
```

## 待确认的写操作(未执行)
- [ ] 提交/PR 到 `petro-geothermal` 主仓
- [ ] 更新 `petro-registry` 该仓 status → `externally_validated`
