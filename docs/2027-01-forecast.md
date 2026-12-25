# 2027年1月香港商业用电研究预测 · January 2027 commercial electricity forecast

**出具时间 / Issued:** 2026-12-25 15:52 HKT (UTC+08:00; 07:52 UTC), before the target calendar month.  
**目标月 / Target:** 2027-01  
**数据截止 / Observation cutoff:** 2026-10 (目标月前三个月 / target minus three months)

| 方法 / Method | 点预测 / Point forecast (TJ) | 名义80%预测区间 / Nominal 80% interval (TJ) |
|---|---:|---:|
| 上年同月 / Seasonal naive | 7,904 | 7,279–8,529 |

## 数据与计算 / Data and method

沿用2026年12月选定的上年同月基准及[模型协议](model-protocol.md)，不调整模型、不参考2026年12月或2027年1月实测。使用香港政府统计处[表915-91201](https://www.censtatd.gov.hk/en/web_table.html?id=915-91201)的商业本地电力用量（`freq=M`, `sv=ELEC_LOCAL`, `USER_TYPE=2`, 单位 TJ），[官方API](https://www.censtatd.gov.hk/api/get.php?full_series=1&id=915-91201&lang=en)。截至出具时最新已公布观测月为2026-10。

The model is unchanged from the December headline forecast. It carries forward the January 2026 observation of 7,903.5264 TJ. The latest 60 available absolute seasonal-naive forecast errors (November 2021 through October 2026) are sorted; the 49th smallest, using `ceil(0.8 × (60+1))`, is 625 TJ. The unrounded interval is 7,278.5264–8,528.5264 TJ; figures in the table are rounded to the nearest TJ.

- 原始点预测 / Unrounded point: 7,903.5264 TJ
- 区间半宽 / Half-width: 625 TJ
- 原始下界与上界 / Unrounded lower and upper: 7,278.5264 and 8,528.5264 TJ

区间为名义覆盖率，不保证真实覆盖率为80%。历史统计数列可能修订；本报告保留出具时数值。1月没有另行重新拟合天气模型，也没有新的天气情景。12月预测和原始报告不变。

## 独立复算 / Reproduction

The following standard-library Python snippet uses the official series with the frozen observation cutoff (the live series may be revised in the future):

```python
import json
from decimal import Decimal
from urllib.request import urlopen

url = "https://www.censtatd.gov.hk/api/get.php?full_series=1&id=915-91201&lang=en"
with urlopen(url, timeout=60) as response:
    data = json.load(response, parse_float=Decimal)
series = {}
for row in data["dataSet"]:
    if row["freq"] == "M" and row["sv"] == "ELEC_LOCAL" and str(row.get("USER_TYPE")) == "2":
        period = row["period"]
        if "202011" <= period <= "202610":
            assert period not in series and row["svDesc"] == "Terajoule"
            value = Decimal(str(row["figure"]))
            assert value.is_finite() and value > 0
            series[period] = value

keys = [f"{year:04d}{month:02d}"
        for year in range(2020, 2027)
        for month in range(1, 13)
        if "202011" <= f"{year:04d}{month:02d}" <= "202610"]
assert len(keys) == 72 and set(keys) == set(series)
errors = sorted(abs(series[key] - series[keys[i-12]])
                for i, key in enumerate(keys) if i >= 12)
assert len(errors) == 60
point = series["202601"]
width = errors[48]
print(point, width, max(Decimal(0), point-width), point+width)
```

## 后续核验 / Verification

Pending official January 2027 commercial electricity consumption. Once published, record the first verified observation, date and source, actual minus forecast, absolute percentage error, and interval coverage in the monthly archive. Do not overwrite this as-issued report. December's verification remains separate.
