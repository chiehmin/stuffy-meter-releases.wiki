# Stuffy Meter 使用說明

> **Languages:** [[English|Home]] | **繁體中文**

歡迎來到 **Stuffy Meter** 空氣品質監測器使用說明（韌體 **v2.0.0**）。

## 快速開始 — 設定您的裝置

- **[[快速入門指南|Quickstart-zh-Hant]]** — 開機、手機 Wi-Fi 配網、網頁儀表板與加到主畫面、常用設定（裝置名稱／中文顯示／夜間模式）、溫濕度與 CO₂ 校正、Telegram 推播通知、Wi-Fi 韌體升級、按鍵與燈號說明及故障排解。
- **[[Telegram 推播設定|Telegram-Alerts-zh-Hant]]** — 即時空氣品質超標通知與 `/status` 查詢指令。
- **[[Prometheus 與 Grafana|Prometheus-and-Grafana-zh-Hant]]** — 透過 Docker Compose 一鍵部署多房間長期歷史紀錄（5 年保留）、現成 Grafana 儀表板、自動探索與告警規則。

![Stuffy Meter](img/user_guide/device-photo-zh.jpg)

Stuffy Meter 是一台 Wi-Fi 空氣品質監測器，可即時量測 **CO₂（二氧化碳）、溫度、相對濕度、露點、絕對濕度與 VOC 指數**，所有功能皆透過內建網頁儀表板管理，不需額外 App 或雲端帳號。

> **自動尋找裝置**：用同一 Wi-Fi 下的手機或電腦開啟 **[cmwang.dev/stuffy-meter](https://cmwang.dev/stuffy-meter)**，即可自動探索區網內的 Stuffy Meter 並一鍵開啟儀表板。

| 版本 | 供電方式 | 主機板 |
| --- | --- | --- |
| **USB 版** | USB-C | `3.2` |
| **電池版** | USB-C + 18650 備援電池（停電時可持續運作約 2–3 天） | `4.1` |

## 智慧家庭與進階整合

- **[Home Assistant 整合（HACS）](https://github.com/chiehmin/ha-stuffy-meter)** — 最簡單的新增方式：100% 本地運作、mDNS 自動探索、**免架設 MQTT Broker**（詳見 [[快速入門指南|Quickstart-zh-Hant#9-整合至-home-assistant-與智慧家庭選用]]）。
- **[[MQTT & Home Assistant|MQTT-and-Home-Assistant]]** — 透過現有 MQTT Broker 連線（**設定 > MQTT**，支援自動探索）。
- **[[REST API|REST-API]]** — 本地 HTTP JSON API，可存取即時數值、1 小時／24 小時／7 天歷史紀錄與裝置設定。
- **[[Prometheus Metrics|Prometheus-Metrics]]** — 本地 `/metrics` 端點，支援 Prometheus 與 Grafana 儀表板。

## 下載檔案

裝置預設會於夜間自動透過 Wi-Fi 更新。韌體更新檔（`.bin`）、3D 列印外殼檔（`.stl`）與 Prometheus + Grafana Docker 監控套件（`stuffy_meter_monitoring_v2.0.0.tar.gz`）皆發布於 [GitHub Releases](https://github.com/chiehmin/stuffy-meter-releases/releases/latest)。
