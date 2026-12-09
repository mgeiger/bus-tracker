# Bus Tracker Domain Glossary

Core terminology used across the Bus Tracker backend (`app.py`), analytics API (`/api/summary-data`), and dashboard UI (`templates/summary.html`).

## Trip Types
- **Departure (Morning Pick Up):** Morning bus pickup at the stop (`type = "departure"`). Rendered in blue (`--morning-color`).
- **Arrival (Afternoon Drop Off):** Afternoon bus drop-off at the stop (`type = "arrival"`). Rendered in rose/red (`--afternoon-color`).

## Statistical Metrics
- **Collection Points (`pts`):** Total number of recorded trip timestamps included in the active school-year filter (`Current Year` or `All Years`) after baseline windowing (5:00 AM–11:00 PM) and IQR outlier filtering. Displayed in the dashboard header pill (`<total> pts · <AM> AM / <PM> PM`).
- **Nominal Time (`avg`):** Arithmetic mean of the filtered collection points for a given day and trip type. Shown as the primary bold time in Daily Focus cards.
- **Earliest Time (`min`):** Earliest recorded filtered timestamp for a given day and trip type. Represents the realistic start of the arrival/pickup window.
- **Latest Time (`max`):** Latest recorded filtered timestamp for a given day and trip type.
- **Range (`min–max`):** Full span from Earliest (`min`) to Latest (`max`) of the IQR-filtered dataset. Used for all text range labels in Daily Focus and Weekly Schedule.
- **5th–95th %ile Band:** Shaded visual region on timeline tracks and trend curves indicating where 90% of typical trips cluster. Used strictly as visual density shading rather than overriding the Min–Max text range.
- **Jitter (`±Xm`):** Sample standard deviation (in minutes) of filtered trip times for a given day and trip type.

## Data Filtering & Schedule Quirks
- **IQR Outlier Filtering:** Applied per `(day_of_week, type)` group whenever `n >= 4`, keeping values within `[Q1 - 1.5 * IQR, Q3 + 1.5 * IQR]` so typos or anomalous school days do not distort scales or ranges.
- **School Year Filter:** `Current Year` spans August 1 through July 31 of the active academic year; `All Years` includes all historical entries.
- **Wednesday Early Dismissal:** School dismisses ~1.5 hours early on Wednesdays (~2:40 PM vs. ~4:00 PM). Afternoon timelines isolate Wednesday on its own dynamic sub-scale, and Trend & Drift charts normalize Wednesday afternoons by the mean offset so regular weekdays remain legible.
