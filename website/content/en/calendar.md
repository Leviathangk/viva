---
title: Calendar
description: A seven-column month grid whose snapshot and selection the application owns.
---

A calendar lays out one month snapshot in seven columns. The month, the selected days and the visible range all come from the caller, so navigation is a state change, not a request.

## Single day

The days array carries `Selected`, `Today` and `Outside` flags. The page builds it and swaps it when the month changes.

```go
days[15].Selected, days[15].Today = true, true
demo.view.Options = calendar.Options{
    MonthTitle: "October 2026", Weekdays: weekdays, Days: days,
    PreviousID: previous, NextID: next,
    PreviousLabel: "Previous month", NextLabel: "Next month",
}
calendar.View("Calendar", &demo.view).FillWidth().MaxWidth(360)
```

## Date range

A range marks its start, the middle days and its end, so the reader sees the span as one shape rather than as two selected days.

```go
demo.view.Options.Days = rangeDays
```

## Navigation

`PreviousID` and `NextID` are the month arrows; a click means the page swaps the snapshot. The calendar never fetches or invents a month.

```go
if demo.view.Clicked(previous) {
    m.monthOffset--
} else if demo.view.Clicked(next) {
    m.monthOffset++
}
```
