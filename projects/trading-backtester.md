# Trading strategy backtester

Python, private code. My first version overstated profit because it missed some stop losses. After the fix I tested 360 settings on two years of gold prices, and none gave reliable evidence of beating simply holding gold. Paper trading only.

## Results

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/backtester-results-dark.png">
  <img alt="Results of all 360 settings: most lost money and only 2 did better than holding gold" src="../images/backtester-results-light.png">
</picture>

## Workflow

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/backtester-workflow-dark.png">
  <img alt="How each trade and each test runs" src="../images/backtester-workflow-light.png">
</picture>

## Code

![The main loop of the backtest engine](../images/backtester-code.png)

<details>
<summary>Copy this code</summary>

```python
for i in range(len(rows) - 1):
    nxt = rows[i + 1]

    if pos:
        accrue(pos, nxt)   # ข้ามคืนเมื่อเปิดแท่งนี้ = โดน swap ก่อนราคาในแท่งจะวิ่ง
        px, why = _try_exit(pos, nxt)
        if px is not None:
            close(pos, px, why, nxt)
        # time-stop: SL/TP ในแท่งชนะเสมอ (เกิดก่อนปิดแท่ง) — ครบเวลาแล้วค่อยปิดที่ close
        elif (max_hold_nights is not None
              and _nights(pos["entry_time"], nxt["time_utc"]) >= max_hold_nights):
            close(pos, _f(nxt, "close_bid" if pos["side"] == "BUY" else "close_ask"),
                  "TIME", nxt)
    elif (sig := signal_fn(i, rows, ctx)) and (a := ctx["atr"][i]):
        # กฎ 1: ตัดสินจากแท่ง i / เข้าที่ราคาเปิดแท่ง i+1 · กฎ 2: BUY จ่าย ask
        # slippage ขาเข้า: market order ฟิลแพงกว่าที่เห็นเสมอ (BUY แพงขึ้น / SELL ถูกลง)
        entry = (_f(nxt, "open_ask") + slip) if sig == "BUY" else (_f(nxt, "open_bid") - slip)
        dist = a * atr_mult
        if dist > 0 and equity > 0:
            pos = {"side": sig, "entry": round(entry, 2), "size": equity * risk_pct / 100 / dist,
                   "sl": round(entry - dist if sig == "BUY" else entry + dist, 2),
                   "tp": round(entry + dist * rr if sig == "BUY" else entry - dist * rr, 2),
                   "entry_time": nxt["time_utc"],
                   "swap": 0.0, "swap_time": nxt["time_utc"]}
            # กฎ 6: แท่งที่เพิ่งเข้า ต้องเช็ค SL/TP ของมันเองทันที
            px, why = _try_exit(pos, nxt)
            if px is not None:
                close(pos, px, why, nxt)
```

</details>

## Checks

![Output of the check script: 17 of 17 checks passed](../images/backtester-program.png)

[Back to my profile](https://github.com/BananaSpaGetti)
