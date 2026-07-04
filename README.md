# Realtime Grade Collector

This is a browser-based realtime grade collection table.

## Features

- Realtime shared table for classmates opening the same link.
- Each student can add and edit their own row.
- Each student can choose whether their scores are public or hidden.
- `mth016` and `mth024` are mutually exclusive.
- Weighted average calculation:
  - `cct012` and `xpu002`: 0 credits
  - `eap045`: 20 credits
  - all other counted subjects: 2.5 credits
- Export visible rows as CSV.

## Files

- `index.html`: realtime version.
- `static_grade_collector.html`: earlier single-user static version.

## Note

The realtime version uses the public Yjs demo WebSocket server. It is useful for short-term classroom testing, but it is not a production privacy or persistence system.
