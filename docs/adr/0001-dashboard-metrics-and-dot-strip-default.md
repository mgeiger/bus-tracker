# ADR 0001: Dashboard Metrics Alignment, Dot Strip Default & Collection Points

- **Status:** Accepted
- **Date:** 2026-12-08

## Context
After the initial mobile-first dashboard redesign, three UX discrepancies remained:
1. The Daily Focus headline read **"Be ready by `<p5>`"**, which conflated the 5th percentile with the actual earliest bus time and framed the card around an unhelpful heuristic rather than the nominal time and true observed range.
2. Text ranges displayed `5th–95th %ile` even though backend IQR outlier filtering already removes extreme anomalies, creating a mismatch between the plotted dots (`min–max`) and the printed window.
3. The Weekly Schedule defaulted to **Range Track** instead of **Dot Strip**, and total sample size (collection points) was not surfaced anywhere on the dashboard.

## Decision
1. **Nominal + Earliest + Min–Max Range in Hero Cards:** Replace "Be ready by" with **Nominal (`avg`)** as the primary bold headline, paired directly with **Earliest (`min`)** and **Range (`min–max`)**.
2. **True Min–Max Text Range with Subtle 5th–95th Shading:** Use `min–max` (post-IQR filtering) for all text ranges in Hero Cards and Weekly Schedule rows. Retain the `5th–95th %ile` box strictly as subtle background shading on the track.
3. **Default to Dot Strip (`Style B`):** Set `Dot Strip` as the default Weekly Schedule view while retaining `Range Track` (`Style A`) as the secondary toggle option.
4. **Header Collection Points Pill:** Display active collection point counts (`<total> pts · <AM> AM / <PM> PM`) as a compact pill in the dashboard header, derived from `chronological_data` so it updates automatically when toggling `Current Year` / `All Years`.

## Consequences
- Every printed time range now matches the outermost plotted dots 1:1.
- Users immediately see data volume/confidence at the top of the page without adding visual clutter to individual day rows.
- Zero backend API schema changes were required because `/api/summary-data` already returns `chronological_data` and `box_plot_data`.
