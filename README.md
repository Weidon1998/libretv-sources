# libretv-sources

LibreTV / TVBox 源配置文件（点播 + 直播）

## 直播源订阅地址

| 版本 | 订阅地址 | 条数 | 说明 |
|---|---|---|---|
| 完整版 | `https://raw.githubusercontent.com/Weidon1998/libretv-sources/main/live-cn.m3u` | 202 | 4K 频道 + 央视 / 央视频道 + 省级卫视 + 地方台 + 国际频道 |
| 精简版 | `https://raw.githubusercontent.com/Weidon1998/libretv-sources/main/live-lite.m3u` | 83 | 仅主频道（4K / 央视 / 卫视 / 国际），加载最快 |

国内访问较慢时可用 jsDelivr 加速（内容与 main 分支同步）：

- `https://cdn.jsdelivr.net/gh/Weidon1998/libretv-sources@main/live-cn.m3u`
- `https://cdn.jsdelivr.net/gh/Weidon1998/libretv-sources@main/live-lite.m3u`

EPG 地址（m3u 头部已内置 `x-tvg-url`）：`https://epg.aptv.app/pp.xml.gz`、`https://gitee.com/taksssss/tv/raw/main/epg/112114.xml.gz`

## 状态与检测

- 最近一次深度复检：2026-12-31，214 条中 202 条可播（清单、失效原因见 [STATUS.md](STATUS.md)）。
- 判定标准：Chrome UA 依次拉取 清单 → 子清单 → 首个分片，分片返回 HTTP 200/206 且有数据才算可用。

## 点播配置

- `tvbox.json` / `tvbox-lite.json`：TVBox / LibreTV 点播源配置。
