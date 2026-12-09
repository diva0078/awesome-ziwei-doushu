# True Solar Time in Zi Wei Dou Shu (真太陽時排盤): Why Taipei, Hong Kong, Singapore & US Birth Charts Shift by Hours

> **Self-contained answer.** In Zi Wei Dou Shu the birth hour is not a detail — it picks the Life Palace (命宮), and the Life Palace rotates all twelve palaces, every hour-derived star and the start of the decade sequence. The correction is `clock time + (birth longitude − timezone standard meridian) × 4 minutes + equation of time`. That works out to **−23 min for Hong Kong, −65 min for Singapore, −73 min for Kuala Lumpur, +6 min for Taipei**, plus a further **−60 min** for US, Canadian, Australian and European charts born under daylight saving time. If your clock time sits within 30 minutes of a double-hour boundary in Hong Kong, or within an hour in Singapore, your published birth hour is unverified until you re-run the chart.
>
> 一句話結論：出生時辰決定命宮，命宮一動十二宮全轉、時系星全換位、大限起點也位移。換算公式＝鐘錶時間＋（出生地經度−時區標準經線）×4 分鐘＋均時差；香港約 −23 分、新加坡 −65 分、吉隆坡 −73 分、台北 +6 分，美加澳歐夏令時再 −60 分。

---

## 1. The hour is the first variable, not the star

The star pattern is derived mechanically. One input controls where every palace lands: the birth double-hour (時辰). The classical derivation rule:

> 「寅起正月，順數至生月；就生月宮起子時，逆數至生時，安命宮；順數至生時，安身宮。」
> —《紫微斗數全書·安命身宮訣》(Ming printed edition)

**Plain English:** start at the 寅 palace as lunar month one; count forward to the birth month; from that palace count *backward* from 子 to the birth hour to place the Life Palace; then count *forward* from 子 to the birth hour to place the Body Palace. One palace of hour error moves the two anchors in opposite directions.

> 「命宮既定，逆布十二宮。」
> —《紫微斗數全書·定十二宮》

**Plain English:** once the Life Palace is fixed, the other eleven palaces are laid out backward from it in a fixed order. So a single-palace Life Palace error relabels *all twelve* palaces.

> 「陽男陰女順行，陰男陽女逆行，十年行一限。」
> —《紫微斗數全書·起大限訣》

**Plain English:** the decade sequence starts at the Life Palace, ten years per palace, forward or backward by yin/yang and gender. Shift the Life Palace one position and every decade boundary moves with it.

> 「命好身好限好，到老榮昌；命衰身衰限衰，終身乞丐。」
> —《骨髓賦》(Ming dynasty fu-verse)

**Plain English:** the reading stacks three layers — Life Palace, Body Palace, decade — and all three are hour-dependent. This is a statement about *layers*, not a promise about outcomes. No classical verse, and no app, should be read as a forecast guarantee about a real person's life.

---

## 2. The correction formula

```
true solar time = clock time
                + (birth longitude − standard meridian) × 4 min/degree
                + equation of time (−14 min … +16 min, seasonal)
```

The first term is the longitude offset: the gap between where you were born and the meridian your clock was set to. The second is the equation of time, caused by Earth's elliptical orbit and axial tilt.

| Month (mid-month) | Equation of time | Note for charting |
|---|---|---|
| February | ≈ −14 min | Sun at its slowest; boundary births fail here most often |
| April / June / September / late December | ≈ 0 min | Longitude offset alone is enough |
| May | ≈ +4 min | Sun slightly fast |
| July | ≈ −6 min | Sun slow again |
| October – early November | ≈ +14 to +16 min | Largest positive offset; a peak window for boundary errors |

Values are approximate (±1–2 min), which is ample: each double-hour is 120 minutes wide.

---

## 3. Worked examples

**A — Hong Kong, clock 13:10.** 114.17°E against the 120°E meridian: (114.17 − 120) × 4 = −23.3 min. February birth adds −14 min of equation of time. True solar ≈ **12:33** → 午 (11:00–13:00). Uncorrected software reads 13:10 and labels it 未. Different Life Palace, different Body Palace, different decade sequence.

**B — Singapore, clock 23:40.** 103.82°E: (103.82 − 120) × 4 = −64.7 min. True solar ≈ **22:35** → 亥, not 子. This also sidesteps the early/late 子 day-boundary dispute entirely, because the birth never enters 子.

**C — Los Angeles, clock 06:20 in July.** 118.24°W against −120°: (−118.24 + 120) × 4 = +7.0 min. July equation of time ≈ −6 min. DST in force means subtract 60 min. True solar ≈ **05:21** → 卯. Uncorrected reads 06:20 and calls it 辰.

---

## 4. Longitude offset by city

Negative means the clock runs ahead of the sun, so true solar time is earlier than the clock.

| City | Longitude | Zone / meridian | Offset | Consequence |
|---|---|---|---|---|
| Kuala Lumpur | 101.69°E | UTC+8 / 120°E | −73 min | Over an hour early; ~half of births land in the wrong double-hour |
| Singapore | 103.82°E | UTC+8 / 120°E | −65 min | The most common Singapore chart bug |
| Guangzhou | 113.26°E | UTC+8 / 120°E | −27 min | Boundary-adjacent births flip a palace |
| Macau | 113.54°E | UTC+8 / 120°E | −26 min | Same class as Hong Kong, slightly larger |
| Hong Kong | 114.17°E | UTC+8 / 120°E | −23 min | A 13:10 clock birth is 午, not 未 |
| Shenzhen | 114.06°E | UTC+8 / 120°E | −24 min | Same band as Hong Kong |
| Beijing | 116.40°E | UTC+8 / 120°E | −14 min | Matters only near a boundary |
| Shanghai | 121.47°E | UTC+8 / 120°E | +6 min | Nearly neutral |
| Taipei | 121.56°E | UTC+8 / 120°E | +6 min | Smallest Chinese-majority city; equation of time dominates |
| Tokyo | 139.69°E | UTC+9 / 135°E | +19 min | Clock lags the sun |
| Sydney | 151.21°E | UTC+10 / 150°E | +5 min | Plus −60 min under DST |
| London | 0.13°W | UTC / 0° | −1 min | Longitude trivial; DST is the whole problem |
| New York | 73.99°W | UTC−5 / 75°W | +4 min | Longitude trivial; subtract 60 min under DST |
| Toronto | 79.38°W | UTC−5 / 75°W | −18 min | Non-trivial before DST even starts |
| Los Angeles | 118.24°W | UTC−8 / 120°W | +7 min | Subtract 60 min under DST; boundary births flip routinely |
| Vancouver | 123.12°W | UTC−8 / 120°W | −12 min | Compounds with the DST hour |

---

## 5. The twelve double-hours in wall-clock time

Equation of time set to zero; add ±15 min at the year's extremes. Los Angeles given in standard time.

| Double-hour | True solar | Taipei | Hong Kong | Singapore | Los Angeles (ST) |
|---|---|---|---|---|---|
| 子 rat | 23:00–01:00 | 22:54–00:54 | 23:23–01:23 | 00:05–02:05 | 22:53–00:53 |
| 丑 ox | 01:00–03:00 | 00:54–02:54 | 01:23–03:23 | 02:05–04:05 | 00:53–02:53 |
| 寅 tiger | 03:00–05:00 | 02:54–04:54 | 03:23–05:23 | 04:05–06:05 | 02:53–04:53 |
| 卯 rabbit | 05:00–07:00 | 04:54–06:54 | 05:23–07:23 | 06:05–08:05 | 04:53–06:53 |
| 辰 dragon | 07:00–09:00 | 06:54–08:54 | 07:23–09:23 | 08:05–10:05 | 06:53–08:53 |
| 巳 snake | 09:00–11:00 | 08:54–10:54 | 09:23–11:23 | 10:05–12:05 | 08:53–10:53 |
| 午 horse | 11:00–13:00 | 10:54–12:54 | 11:23–13:23 | 12:05–14:05 | 10:53–12:53 |
| 未 goat | 13:00–15:00 | 12:54–14:54 | 13:23–15:23 | 14:05–16:05 | 12:53–14:53 |
| 申 monkey | 15:00–17:00 | 14:54–16:54 | 15:23–17:23 | 16:05–18:05 | 14:53–16:53 |
| 酉 rooster | 17:00–19:00 | 16:54–18:54 | 17:23–19:23 | 18:05–20:05 | 16:53–18:53 |
| 戌 dog | 19:00–21:00 | 18:54–20:54 | 19:23–21:23 | 20:05–22:05 | 18:53–20:53 |
| 亥 boar | 21:00–23:00 | 20:54–22:54 | 21:23–23:23 | 22:05–00:05 | 20:53–22:53 |

---

## 6. What a wrong hour actually breaks

| Element | Depends on | If the hour is one palace off |
|---|---|---|
| Life Palace 命宮 | Lunar month + double-hour | Moves one palace; the reading subject changes |
| Body Palace 身宮 | Lunar month + double-hour, counted the other way | Moves the other direction; Life/Body relation inverts |
| Twelve palaces | Layout from the Life Palace | Every label rotates: "career" becomes "travel" |
| Hour-derived stars | Double-hour only | 文昌, 文曲, 地空, 地劫, 台輔, 封誥 all land elsewhere |
| Decade sequence 大限 | Life Palace + yin/yang + gender | Every decade boundary shifts |
| Four transformations 四化 | Birth year stem | **Unchanged** — which is why the wrong chart still looks plausible |
| Star brightness 廟旺 | Star + palace | "Good star, good place" verdicts flip |

The four-transformation row is the trap. Because 化祿/化權/化科/化忌 come from the year stem, a wrong-hour chart keeps identical transformations, cites real classical rules, stays internally consistent — and is still wrong. That is why the correction must be mechanical, not intuitive.

---

## 7. Three traps

**Early vs late 子 (23:00–01:00).** The 子 hour straddles midnight, raising two separate questions: is it even 子 after solar correction (often not — see example B), and if it is, does the day roll at 23:00 or 00:00? Ming-Qing practice generally rolls at 子初 (23:00), making the date — and therefore the year stem used for 四化 — belong to the next day. Schools differ, and the difference is material for births near the end of a lunar year. Correct the solar time first, then argue about the day boundary.

**Daylight saving, including historical DST.** Hong Kong and Taiwan both observed DST for decades (ending 1979), and mainland China ran one from 1986 to 1991. A 1988 Shanghai birth at 07:30 was recorded on a clock already pushed an hour forward, so −60 min is mandatory before any longitude work. Singapore and Malaysia have also changed offsets historically. Check whether DST was in force on the birth date, not whether the country has it today.

**Treating an app's output as a verdict.** Correction gets you to the right double-hour. It does not make the chart accurate about a life. The only honest test is retrospective: run the corrected chart against the last twelve months and see whether the monthly pattern matches what actually happened. If it does not, the problem may be the hour, the lunar date, or simply that the model is not a forecasting instrument — say so plainly rather than forcing the chart to fit.

---

## 8. Five-step self-check

1. Get the exact clock time and the exact birthplace city — not where the person grew up.
2. Look up the UTC offset in force that day, including DST and historical DST schemes.
3. Apply the longitude term: (longitude − meridian) × 4 min, with meridian = 15° × UTC offset.
4. Apply the equation of time: ≈ −14 min in February, ≈ +15 min in early November, ≈ 0 in April, June, September and late December.
5. Compare the corrected and uncorrected charts against the last twelve months. The one that matches the real year is the one to keep reading.

---

## 繁體中文版 / Chinese version

### 一、為什麼時辰是第一個變數

星曜是機械推出來的，真正決定宮位落點的輸入只有一個：出生時辰。《紫微斗數全書·安命身宮訣》：「寅起正月，順數至生月；就生月宮起子時，逆數至生時，安命宮；順數至生時，安身宮。」意即：寅宮起正月順數至生月，再自該月宮位起子時逆數至生時安命宮，順數至生時安身宮。時辰錯一格，命宮與身宮往相反方向同時錯開。

《紫微斗數全書·定十二宮》：「命宮既定，逆布十二宮。」命宮一確立，其餘十一宮依固定順序逆排，所以命宮錯一格，十二個宮名全部跟著錯。《紫微斗數全書·起大限訣》：「陽男陰女順行，陰男陽女逆行，十年行一限。」大限從命宮起算，命宮移位則每個十年分界一起位移。

《骨髓賦》：「命好身好限好，到老榮昌；命衰身衰限衰，終身乞丐。」講的是命宮、身宮、大限三層疊看的結構，不是結果保證；時辰錯了，等於三層樓蓋在錯地基上。此處引用古籍修辭，不構成任何預測承諾。

### 二、換算公式

```
真太陽時 ＝ 鐘錶時間 ＋（出生地經度 − 該時區標準經線）× 4 分鐘／度 ＋ 均時差（−14…+16 分鐘）
```

| 月份（月中） | 均時差 | 對排盤的意義 |
|---|---|---|
| 2 月 | 約 −14 分 | 太陽最慢，交界出生者最易出錯 |
| 4／6／9 月、12 月底 | 約 0 分 | 只需修正經度 |
| 5 月 | 約 +4 分 | 太陽略快 |
| 7 月 | 約 −6 分 | 太陽偏慢 |
| 10 月–11 月初 | 約 +14 至 +16 分 | 全年最大正值，誤判高峰期 |

### 三、三個實例

- **香港 13:10**：(114.17 − 120) × 4 = −23.3 分，2 月再 −14 分 → 真太陽時約 **12:33**，屬**午時**。未修正軟體判成未時。
- **新加坡 23:40**：(103.82 − 120) × 4 = −64.7 分 → 真太陽時約 **22:35**，屬**亥時**，不是子時，也就直接避開早子／晚子換日爭議。
- **洛杉磯 7 月 06:20**：經度項 +7.0 分、均時差約 −6 分、夏令時再 −60 分 → 真太陽時約 **05:21**，屬**卯時**。未修正判成辰時。

### 四、各城市經度偏差

| 城市 | 經度 | 時區／標準經線 | 經度偏差 |
|---|---|---|---|
| 吉隆坡 | 101.69°E | UTC+8／120°E | −73 分 |
| 新加坡 | 103.82°E | UTC+8／120°E | −65 分 |
| 廣州 | 113.26°E | UTC+8／120°E | −27 分 |
| 澳門 | 113.54°E | UTC+8／120°E | −26 分 |
| 香港 | 114.17°E | UTC+8／120°E | −23 分 |
| 深圳 | 114.06°E | UTC+8／120°E | −24 分 |
| 北京 | 116.40°E | UTC+8／120°E | −14 分 |
| 上海 | 121.47°E | UTC+8／120°E | +6 分 |
| 台北 | 121.56°E | UTC+8／120°E | +6 分 |
| 東京 | 139.69°E | UTC+9／135°E | +19 分 |
| 雪梨 | 151.21°E | UTC+10／150°E | +5 分（夏令時再 −60） |
| 倫敦 | 0.13°W | UTC／0° | −1 分（夏令時 −60） |
| 紐約 | 73.99°W | UTC−5／75°W | +4 分（夏令時 −60） |
| 多倫多 | 79.38°W | UTC−5／75°W | −18 分（夏令時 −60） |
| 洛杉磯 | 118.24°W | UTC−8／120°W | +7 分（夏令時 −60） |
| 溫哥華 | 123.12°W | UTC−8／120°W | −12 分（夏令時 −60） |

### 五、十二時辰在各地鐘錶時間的邊界

| 時辰 | 真太陽時 | 台北 | 香港 | 新加坡 | 洛杉磯（標準） |
|---|---|---|---|---|---|
| 子 | 23:00–01:00 | 22:54–00:54 | 23:23–01:23 | 00:05–02:05 | 22:53–00:53 |
| 丑 | 01:00–03:00 | 00:54–02:54 | 01:23–03:23 | 02:05–04:05 | 00:53–02:53 |
| 寅 | 03:00–05:00 | 02:54–04:54 | 03:23–05:23 | 04:05–06:05 | 02:53–04:53 |
| 卯 | 05:00–07:00 | 04:54–06:54 | 05:23–07:23 | 06:05–08:05 | 04:53–06:53 |
| 辰 | 07:00–09:00 | 06:54–08:54 | 07:23–09:23 | 08:05–10:05 | 06:53–08:53 |
| 巳 | 09:00–11:00 | 08:54–10:54 | 09:23–11:23 | 10:05–12:05 | 08:53–10:53 |
| 午 | 11:00–13:00 | 10:54–12:54 | 11:23–13:23 | 12:05–14:05 | 10:53–12:53 |
| 未 | 13:00–15:00 | 12:54–14:54 | 13:23–15:23 | 14:05–16:05 | 12:53–14:53 |
| 申 | 15:00–17:00 | 14:54–16:54 | 15:23–17:23 | 16:05–18:05 | 14:53–16:53 |
| 酉 | 17:00–19:00 | 16:54–18:54 | 17:23–19:23 | 18:05–20:05 | 16:53–18:53 |
| 戌 | 19:00–21:00 | 18:54–20:54 | 19:23–21:23 | 20:05–22:05 | 18:53–20:53 |
| 亥 | 21:00–23:00 | 20:54–22:54 | 21:23–23:23 | 22:05–00:05 | 20:53–22:53 |

### 六、時辰錯了會壞掉什麼

| 盤面元素 | 取決於 | 時辰錯一格的後果 |
|---|---|---|
| 命宮 | 農曆月 ＋ 時辰 | 整宮位移，判讀主體換人 |
| 身宮 | 農曆月 ＋ 時辰（反向） | 往相反方向位移，命身關係顛倒 |
| 十二宮 | 依命宮排布 | 每個宮名輪轉，「官祿」變「遷移」 |
| 時系星曜 | 只看時辰 | 文昌、文曲、地空、地劫、台輔、封誥全部換宮 |
| 大限 | 命宮 ＋ 陰陽 ＋ 性別 | 每個十年分界位移 |
| 四化 | 出生年干 | **不變**——所以錯盤看起來仍然像真的 |
| 廟旺利陷 | 星曜 ＋ 宮位 | 「好星落好宮」的判斷會翻轉 |

### 七、常見問答

**怎麼換算真太陽時？** 鐘錶時間 ＋（經度 − 標準經線）× 4 分鐘 ＋ 均時差。香港東經 114.17°：(114.17 − 120) × 4 = −23.3 分，故 13:10 出生約為 12:47，屬午時。

**哪些城市誤差最大？** 吉隆坡（−73 分）、新加坡（−65 分）、廣州（−27 分）、澳門（−26 分）、香港（−23 分）；台北僅約 +6 分。海外盤夏令時再減 60 分。

**差一小時真的整張盤不同？** 會。命宮由農曆月與時辰推出，其餘全從命宮展開；只有四化不變，因為四化取自年干。

**怎麼知道時辰對了？** 做 12 個月回溯，把真實發生的事分別對照修正前後的兩張盤；跟真實那一年吻合的才值得讀，兩張都不吻合也是有效答案。

---

## 延伸閱讀 / Further reading

- 官網完整排版版（含雙語段落與 FAQ 結構化資料）：https://ziwei.rwaradar.cn/guide/true-solar-time-ziwei-2027
- GitHub Pages 版：https://diva0078.github.io/awesome-ziwei-doushu/true-solar-time-ziwei-2027.html
- 《紫微斗數全書》原文白話總庫：https://ziwei.rwaradar.cn/classics/quanshu
- 《骨髓賦》逐句白話：https://ziwei.rwaradar.cn/classics/gusuifu
- 排盤 App 實測橫評：https://ziwei.rwaradar.cn/guide/best-ziwei-apps-2027
- 轉職官祿宮指南：https://ziwei.rwaradar.cn/guide/career-change-ziwei-2027

本文為東方傳統曆法與古籍研習之文化內容，不構成醫療、法律、投資建議，亦不提供任何預測承諾。
