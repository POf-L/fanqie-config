# fanqie-config

`Fanqie-novel-Downloader` 客户端的零服务器远程公告与赞助推广配置仓库（通过 GitHub Pages + jsDelivr + Raw 三级兜底分发）。

## 配置文件说明（`notice.json`）

- `ad_force_show`：`true` 表示强制展示广告位（用户不可隐藏、设置页开关锁定）；`false` 表示允许用户关闭或隐藏。
- `ad_rotate_seconds`：多条广告自动轮播间隔（秒，范围 `3`~`120`，默认 `10`）。
- `announcements`：远程公告列表（不可隐藏，清空数组即不展示）。
- `ads`：赞助/广告列表，支持放多条自动轮播，点击整张卡片即可跳转至 `target_url`（仅允许 `https://`）。

## 访问地址

- GitHub Pages：`https://pof-l.github.io/fanqie-config/notice.json`
- jsDelivr CDN：`https://cdn.jsdelivr.net/gh/POf-L/fanqie-config@main/notice.json`
- GitHub Raw：`https://raw.githubusercontent.com/POf-L/fanqie-config/main/notice.json`
