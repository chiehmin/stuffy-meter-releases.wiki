# Prometheus Metrics Exporter

## Scraping with Prometheus

Every Stuffy Meter exposes Prometheus text-format metrics at `http://<host>/metrics` (public, no authentication required).

### Quick test

```sh
curl -s http://stuffymeter-a1b2c3.local/metrics
```

### Example `prometheus.yml`

```yaml
scrape_configs:
  - job_name: stuffy-meter
    scrape_interval: 15s
    scrape_timeout: 5s
    static_configs:
      - targets:
          - 192.168.1.42:80
        labels:
          room: Living room
      - targets:
          - 192.168.1.43:80
        labels:
          room: Bedroom
```

### Useful PromQL Queries

```promql
# Current CO2 (ppm) per room
scd41_co2_ppm

# VOC index and temperature
sgp40_voc_index
scd41_temperature_celsius

# Air quality level (1=good, 2=moderate, 3=poor, 4=bad)
stuffymeter_air_quality_level{source="overall"}

# Battery edition (board 4.1): battery level and power cuts over the last 24 h
stuffymeter_battery_percent
increase(stuffymeter_power_losses_total[24h])
increase(stuffymeter_battery_seconds_total[24h])
```

## Prometheus `/metrics`

Names of the previous firmware are kept, so existing Grafana dashboards work
unchanged. Sample lines are omitted while a value is invalid.

| Metric | Type | Notes |
| --- | --- | --- |
| `scd41_co2_ppm` | gauge | legacy |
| `scd41_temperature_celsius` | gauge | legacy |
| `scd41_humidity_percent` | gauge | legacy |
| `sgp40_voc_index` | gauge | legacy, omitted during warm-up |
| `sgp40_voc_raw` | gauge | legacy |
| `esp32_uptime_seconds` | counter | legacy |
| `esp32_free_heap_bytes` | gauge | legacy |
| `esp32_reset_reason{reason}` | gauge | legacy, value 1 |
| `esp32_wifi_rssi_dbm` | gauge | legacy, omitted when not on Wi-Fi |
| `sensor_ok{sensor="scd41"\|"voc"}` | gauge | legacy, 0/1 |
| `sensor_errors_total{sensor}` | counter | legacy |
| `i2c_bus_recoveries_total` | counter | legacy |
| `sensor_power_cycles_total` | counter | legacy |
| `display_ok` | gauge | legacy |
| `backlight_duty_percent` | gauge | legacy |
| `stuffymeter_info{id,hostname,version,hw_rev,board,idf}` | gauge | value 1; `board` is `3.2` or `4.1` |
| `stuffymeter_dew_point_celsius` | gauge | |
| `stuffymeter_absolute_humidity_grams_per_cubic_meter` | gauge | |
| `stuffymeter_air_quality_level{source="overall"\|"co2"\|"voc"}` | gauge | 0 unknown, 1 good .. 4 bad |
| `esp32_min_free_heap_bytes` | gauge | |
| `esp32_largest_free_block_bytes` | gauge | |
| `stuffymeter_boot_count` | gauge | |
| `stuffymeter_wifi_disconnects_total` | counter | |
| `stuffymeter_mqtt_connected` | gauge | |
| `stuffymeter_ota_pending_verify` | gauge | |
| `stuffymeter_time_synced` | gauge | |
| `stuffymeter_voc_warmup_seconds` | gauge | seconds left in the VOC blackout |
| `stuffymeter_usb_power` | gauge | boards 4.x only: 0/1, USB present |
| `stuffymeter_on_battery` | gauge | boards 4.x only: 0/1, running from the cell |
| `stuffymeter_battery_present` | gauge | boards 4.x only: 0/1, cell connected (switch ON) |
| `stuffymeter_battery_volts` | gauge | boards 4.x only: cell voltage, 0 without a cell |
| `stuffymeter_battery_percent` | gauge | boards 4.x only: 0..100, 0 without a cell |
| `stuffymeter_charging` | gauge | boards 4.x only: 0/1, inferred (see `power` above) |
| `stuffymeter_battery_seconds_total` | counter | boards 4.x only: seconds on battery since boot |
| `stuffymeter_power_losses_total` | counter | boards 4.x only: USB -> battery switches since boot |

A board 4.x does not restart when USB goes away, so the two counters keep
counting across a power cut even when the monitoring host and the router are down meanwhile:
`increase()` over the gap in the scrapes still shows the time on battery and
the number of cuts.
