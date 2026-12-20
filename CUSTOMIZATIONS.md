# 個人客製化與版本控制說明（Branch: `m`）

本分支 (`m`) 基於上游 [AdrienPoupa/docker-compose-nas](https://github.com/AdrienPoupa/docker-compose-nas) 維護，保存本機實際運行環境的客製化設定；`origin/master` 則保留原本的通用安裝腳本與中文安裝教學，彼此互不覆蓋。

---

## 一、分支與同步策略

| Remote / Branch | 用途 |
| --- | --- |
| `upstream/master` | 上游原始專案（`AdrienPoupa/docker-compose-nas`） |
| `origin/master` | 個人 fork 的通用安裝版（含 `install.sh`、`README_zh.md`） |
| `origin/m`（本分支） | 本機正式 NAS 服務版控分支 |

### 日後同步上游建議流程

```bash
git fetch upstream
git merge --no-commit upstream/master
# 檢查衝突（主要為 docker-compose.yml、adguardhome/docker-compose.yml、.gitignore）
# 務必保留下方列出的客製化項目與記憶體上限微調
docker compose config --quiet
git commit -m "chore: merge upstream/master"
docker compose up -d
git push origin m
```

---

## 二、相對上游的客製化修改清單

### 1. `docker-compose.yml`

| 服務 | 客製化內容 | 原因 / 備註 |
| --- | --- | --- |
| `traefik` | `networks.default.aliases` 加入 `${TELDRIVE_HOSTNAME}` | 讓同網路容器可正確解析 Teldrive 網域 |
| `vpn` | 改用 `qmcgaw/gluetun:latest`（取代上游 `docker-wireguard-pia`） | 支援 WireGuard (`WIREGUARD_PRIVATE_KEY`)、自訂 `VPN_PROVIDER` / `SERVER_COUNTRIES`、內建 `HTTPPROXY=on`（`8888/tcp`）、開放 `3033`/`8080`/`6881` 與 `ping 1.1.1.1` 健康檢查 |
| `radarr4k` | 新增獨立 4K Radarr 服務（`profile: radarr4k`） | 掛載 `/radarr4k` 與 Homepage widget，對齊上游資源限制（`mem_limit: 384m`、`pids_limit: 200`、`no-new-privileges:true`、`autoheal=true`） |
| `sonarr` / `radarr` / `radarr4k` / `bazarr` / `jellyfin` / `homepage` | 加入 `depends_on: rclone-tg: condition: service_healthy` | 確保 Teldrive FUSE 掛載完成後才啟動媒體與面板服務 |
| `jellyfin` | 改掛於 `${BASE_HOSTNAME}/jellyfin`；`mem_limit` 調整為 **`2g`**（上游為 `1g`） | 獨立根網域入口，並保留串流/掃描記憶體餘裕 |
| `seerr` | 加入 `user: "${USER_ID}:${GROUP_ID}"` | 避免 `/app/config` 檔案權限與宿主機不一致 |
| `flaresolverr` | `mem_limit` 調整為 **`1536m`**（上游為 `512m`） | 滿足 nodriver Chromium 需求，同時防止記憶體無限膨脹 |
| `homepage` | 加入 `init: true` | 避免子程序變成 zombie process |

### 2. `adguardhome/docker-compose.yml`

- **埠位調整**：註解掉 `68/tcp`、`68/udp`（避免與宿主機 DHCP 衝突）。
- **獨立 DoH 與管理介面白名單**：
  - `/dns-query` 走獨立 router `adguard-doh`（對外開放 DoH）。
  - 主管理介面 `adguardhome` 掛載 `adguardhome-ipwhitelist` middleware，僅允許 Tailscale 與 Docker 內網段（`100.64.0.0/10,172.16.0.0/12`）存取。
- **Homepage widget**：改用內網位址 `http://adguardhome:3000`。
- **記憶體上限微調**：`mem_limit` 由上游 `256m` 調高至 **`768m`**（本機實測常駐約 260–386 MiB）。

### 3. `teldrive/docker-compose.yml`（新增模組，`profile: teldrive`）

本檔僅包含容器編排設定（所有密碼、金鑰與網域皆透過 `.env` 注入，不含機密），包含四個服務：

- **`postgres`（`groonga/pgroonga:latest-alpine-17`）**：Teldrive 資料庫（含 `pgcrypto`、`pg_trgm`、`pgroonga`）。
- **`teldrive`（`ghcr.io/tgdrive/teldrive:2.0.19`）**：
  - 使用 Teldrive v2 架構，鎖定明確版本號避免非預期大改版。
  - 設定檔掛載至 `/home/nonroot/.teldrive/config.toml:ro`。
  - 使用獨立 volume `teldrive_image_cache:/var/cache/teldrive/images` 持久化縮圖快取。
  - 環境變數 `TELDRIVE_SECURITY_DATA_KEY` 必須為 **32-byte Base64**。
- **`rclone-tg`（`ghcr.io/tgdrive/rclone:1.76.1`）**：
  - 使用 `tgdrive/rclone` fork，改以 Teldrive v2 `api_key` 認證。
  - 將 `teldrive:tvbox` 掛載至 `${DATA_ROOT}/tvbox:shared` 供 Jellyfin / *arr 使用，並掛載 `${DATA_ROOT}/backups:/backups:shared` 供每日備份上傳。
  - 因 rclone 1.76 移除 `--rc-web-gui`，改以 `--rc-files /data/vfs_cache/webgui/current/build` 在 `https://${TELDRIVE_HOSTNAME}/rclone/` 提供原本的 Rclone WebUI 與 RC API。
- **`imgproxy`**：掛載於 `https://${TELDRIVE_HOSTNAME}/imgproxy`。

### 4. `update-config.sh`

- 將 `radarr4k` 納入自動設定迴圈，並於 `update_bazarr_config` 中自動寫入 `use_radarr4k: true`、`RADARR4K_API_KEY` 與 `/radarr4k` 連線資訊。

### 5. `.gitignore`

- 在上游基礎上新增本機忽略項目：
  - `/teldrive/*` + `!/teldrive/docker-compose.yml`（僅追蹤 compose 檔，忽略 `config.toml`、`postgres_data/`、`rclone/`、`storage.db`）
  - `/rclone/`、`/gluetun/`、`/yt-dlp-webui/`、`backup.log`、`backup.sh`

---

## 三、未納入 Git 版控的本機檔案（換機還原清單）

以下檔案包含憑證、金鑰或本機資料，**刻意排除在 Git 之外**，需透過每日備份或獨立金鑰備份還原：

- 根目錄：`.env`、`docker-compose.override.yml`、`backup.sh`
- Teldrive：`teldrive/config.toml`（含 `signing-key`、`data-key`、`encryption.keys`）、`teldrive/rclone/rclone.conf`（含 v2 `api_key`）、`teldrive/postgres_data/`
- 其他自訂模組：`gluetun/`、`rclone/`、`yt-dlp-webui/`、`yt-dlp-webui-custom/`

---

## 四、個人維護紀錄

### 2026-12-20
- **Teldrive 大改版升級（`1.8.3` → `2.0.19`）**：
  - 完整備份 v1 PostgreSQL（`pg_dumpall` + 冷備份）與所有設定檔。
  - 轉換為 v2 `config.toml`（保留原加密金鑰為 `version 1` 以相容既有 5,934 個加密檔案，並改用 32-byte Base64 `data-key`）。
  - 執行 `teldrive check` 完成 v1 → v2 資料庫遷移。
  - 升級 `rclone-tg` 至 `ghcr.io/tgdrive/rclone:1.76.1`，改用 v2 `api_key`，並以 `--rc-files` 恢復 `/rclone/` WebUI。
- **合併上游 `upstream/master`（至 `bfb9c26`）**：
  - 升級 Traefik `3.7` → `v3.8`。
  - 導入容器資源上限（並調高 `adguardhome`、`flaresolverr`、`jellyfin` 上限）、opt-in `autoheal`、Watchtower 04:00 排程、VueTorrent 新 mod 與 `qbittorrent-watchdog`。
