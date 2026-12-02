## 1.0.2 2026-12-02 <code at nfrastack dot com>

   ### Changed
      - use live brightness values for control center sliders
      - use friendly device names in discovery

## 1.0.1 2026-12-01 <code at nfrastack dot com>

   ### Changed
      - migrate dank widgets to d widgets for dms 2.2 compatibility
      - use starticon instead of deprecated lefticon on sliders
      - use pluginid instead for settings


## 1.0.0 2026-05-03 <code at nfrastack dot com>

   ### Added
      - Initial release
      - Variant-aware bar pill: one slider per configured device
      - Control Center entry that aggregates all variants flagged for CC into a single detail panel
      - Auto device discovery via `dms brightness list` with sysfs scan fallback
      - Per-variant `Show OSD when adjusting` toggle
      - Reactive sysfs updates so external brightness changes (Fn keys, `brightnessctl`) reflect in the pill immediately
      - Configurable minimum-percent floor and wheel/keyboard step per variant
