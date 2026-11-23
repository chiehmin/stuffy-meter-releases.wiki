# Prometheus 與 Grafana 監控系統設定

> **Languages:** [[English|Prometheus-and-Grafana]] | **繁體中文**

在任何安裝 Docker 的機器（Linux 伺服器、Raspberry Pi、迷你電腦、Synology NAS、macOS 或 Windows）部署這套 **Prometheus + Grafana** 監控系統，即可保存**長達 5 年的多房間空氣品質歷史紀錄**、檢視預先建置好的儀表板、記錄電池版的停電歷程，並設定自訂告警通知；若您已有 Prometheus 伺服器，也可直接抓取裝置的 `/metrics` 端點。

## 目錄

- [包含內容](#包含內容)
- [步驟一：下載並解壓縮監控套件](#步驟一下載並解壓縮監控套件)
- [步驟二：使用 Docker 初始化並啟動](#步驟二使用-docker-初始化並啟動)
- [步驟三：確認 Prometheus 已成功抓取監測器](#步驟三確認-prometheus-已成功抓取監測器)
- [步驟四：開啟 Grafana 儀表板](#步驟四開啟-grafana-儀表板)
- [設定房間名稱與手動指定 IP](#設定房間名稱與手動指定-ipdocker-desktop固定-ip)
- [告警通知與常用指令](#告警通知與常用指令)
- [進階：直接抓取與 `/metrics` 指標參考](#進階直接抓取與-metrics-指標參考)

## 包含內容

- **Air quality（空氣品質）儀表板**（Grafana 預設首頁）：一次查看各房間即時 CO₂、空氣品質等級、溫度、濕度與 VOC 指數，以及 24 小時／7 天趨勢圖、良好空氣時間佔比、每日平均 CO₂、露點與絕對濕度。
- **Monitors（裝置與電力）儀表板**：每台監測器的連線狀態、韌體與硬體版本、USB／電池供電時間軸與停電紀錄、電池電量與電壓、Wi-Fi 訊號、剩餘記憶體、運行時間、重啟次數與感測器異常統計。
- **mDNS 自動探索**：在 Linux、Raspberry Pi 或 NAS 主機上會自動探索同區網內的 Stuffy Meter（`_stuffymeter._tcp`），新增監測器不需手動設定 IP。
- **內建 6 組 Grafana 告警規則**：裝置離線、CO₂ 持續不佳超過 10 分鐘、感測器異常、頻繁重啟、切換至電池供電、電量過低。

![Grafana 空氣品質儀表板範例畫面](img/home.png)

## 步驟一：下載並解壓縮監控套件

前往 [GitHub 最新版本頁面](https://github.com/chiehmin/stuffy-meter-releases/releases/latest) 下載 **`stuffy_meter_monitoring_v2.0.1.tar.gz`**（內含 `docker-compose.yml`、`.env.example`、`prometheus/prometheus.yml`、預先設定好的 Grafana 儀表板與告警規則、mDNS 探索服務與 `stack.sh`）：

```sh
tar -xzf stuffy_meter_monitoring_v2.0.1.tar.gz
cd stuffy-meter-monitoring
```

## 步驟二：使用 Docker 初始化並啟動

主機需安裝 Docker 與 Compose 外掛（`docker compose`）。

**Linux／Raspberry Pi／NAS／macOS 推薦方式（使用 `stack.sh`：自動產生隨機 Grafana 密碼並避開已佔用的 Port）**：

```sh
bash stack.sh init
bash stack.sh up
```

`stack.sh init` 會在畫面上顯示自動產生的 Grafana `admin` 密碼（日後隨時可用 `bash stack.sh password` 重新查詢）。

**Windows PowerShell 或直接使用標準 `docker compose`（不需 `bash`）**：

```sh
cp .env.example .env       # 編輯 .env 並設定 GRAFANA_ADMIN_PASSWORD
mkdir -p data/prometheus data/grafana
docker compose up -d
```

## 步驟三：確認 Prometheus 已成功抓取監測器

啟動約一分鐘後，在瀏覽器開啟 **`http://<主機 IP>:9090/targets`**（本機可填 `localhost`），在 `stuffymeter` 清單下應可看到區網內每台監測器都顯示綠色 **`UP`**：

![Prometheus Targets 頁面顯示多台 Stuffy Meter 狀態為 UP](img/prometheus-targets.png)

## 步驟四：開啟 Grafana 儀表板

在瀏覽器開啟 **`http://<主機 IP>:3000`**，使用帳號 **`admin`** 與步驟二的密碼登入。首頁即會直接顯示 **Air quality** 儀表板；點擊上方 **Stuffy Meter · Monitors** 可切換查看各台裝置的健康狀態、停電紀錄與電池曲線：

![Grafana Monitors 與電力監控儀表板畫面](img/devices.png)

## 設定房間名稱與手動指定 IP（Docker Desktop／固定 IP）

- **為自動探索的監測器命名房間**：編輯 `targets/rooms.yml`，每行填寫一台（`<裝置 ID>: 客廳`，6 碼 ID 可在機身「裝置資訊」頁或主機名稱 `stuffymeter-<id>` 查看），修改後不需重啟容器即可熱套用：
  ```sh
  bash stack.sh reload
  ```
- **Docker Desktop（macOS／Windows）或手動指定 IP**：Docker Desktop 的虛擬網路無法跨區網接收 mDNS 廣播，請改在 `targets/static.yml` 填入監測器 IP 後執行 `bash stack.sh reload`：
  ```yaml
  - targets: ["192.168.1.42:80"]
    labels:
      room: 客廳
      instance: stuffymeter-a1b2c3
  ```

## 告警通知與常用指令

- **告警通知管道**：6 組告警規則已預先載入於 Grafana 的 **Alerting → Alert rules**。前往 **Alerting → Contact points** 新增通知管道（Telegram、Email、Slack、Discord、ntfy 等）即可接收推播。
- **常用管理指令**（在 `stuffy-meter-monitoring/` 目錄下執行）：
  - `bash stack.sh status` — 查看服務健康度、連接埠與目前已探索的監測器
  - `bash stack.sh reload` — 不中斷重新載入 `targets/rooms.yml`、`targets/static.yml`、儀表板與告警規則
  - `bash stack.sh password` — 查看 Grafana 管理員密碼
  - `bash stack.sh logs [prometheus|grafana|discovery]` — 查看容器日誌
  - `bash stack.sh down` — 停止容器（所有歷史資料保留於 `data/` 中）

---

## 進階：直接抓取與 `/metrics` 指標參考

每台 Stuffy Meter 皆於 `http://<主機>/metrics` 公開提供 Prometheus 文字格式指標（免登入密碼）。

### 快速測試

```sh
curl -s http://stuffymeter-a1b2c3.local/metrics
```

### `prometheus.yml` 範例

```yaml
scrape_configs:
  - job_name: stuffymeter
    scrape_interval: 15s
    scrape_timeout: 5s
    static_configs:
      - targets:
          - 192.168.1.42:80
        labels:
          room: 客廳
      - targets:
          - 192.168.1.43:80
        labels:
          room: 臥室
```

### 常用 PromQL 查詢

```promql
# 各房間目前 CO2（ppm）
scd41_co2_ppm

# VOC 指數與溫度
sgp40_voc_index
scd41_temperature_celsius

# 空氣品質等級（1=良好、2=普通、3=偏高、4=不佳）
stuffymeter_air_quality_level{source="overall"}

# 電池版（4.1）：電池電量與過去 24 小時停電統計
stuffymeter_battery_percent
increase(stuffymeter_power_losses_total[24h])
increase(stuffymeter_battery_seconds_total[24h])
```

### 公開指標清單（`/metrics`）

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
