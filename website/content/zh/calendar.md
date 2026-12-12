---
title: 日历
description: 七列月历，月份快照与选择状态由应用持有。
---

日历把一个月快照排成七列。月份、选中日期和可见范围都来自调用方，所以翻月是一次状态变化，而不是一次请求。

## 单日选择

days 数组带 `Selected`、`Today` 与 `Outside` 标记。页面构建它，并在月份变化时替换它。

```go
days[15].Selected, days[15].Today = true, true
demo.view.Options = calendar.Options{
    MonthTitle: "2026 年 10 月", Weekdays: weekdays, Days: days,
    PreviousID: previous, NextID: next,
    PreviousLabel: "上个月", NextLabel: "下个月",
}
calendar.View("日历", &demo.view).FillWidth().MaxWidth(360)
```

## 日期范围

范围标出起点、中间日期与终点，读者看到的是一个连续的区间，而不是两个孤立的选中日。

```go
demo.view.Options.Days = rangeDays
```

## 导航

`PreviousID` 与 `NextID` 是月份箭头；点击意味着页面替换快照。日历不会自己获取或编造月份。

```go
if demo.view.Clicked(previous) {
    m.monthOffset--
} else if demo.view.Clicked(next) {
    m.monthOffset++
}
```
