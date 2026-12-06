# PortableCast 省级离线地图

在便携投屏 APP 的「设置 → 离线地图缓存」中选择省份下载，或从 [Releases](https://github.com/WuyongLab/portablecast-offline-maps/releases) 手动下载对应的 `.pcmap`，再选择「导入省级地图包」。使用离线路网时，可在 APP 中退出仅在线模式。

每包为 z14 的 PCMAP001，包含小窗所需的道路、桥梁和隧道的分层标记及底图地物。APP 使用 `province-maps.json` 校验文件字节数和 SHA-256。

数据来自 2026-11-30 的 [Geofabrik 中国](https://download.geofabrik.de/asia/china/)（含港澳）、[台湾](https://download.geofabrik.de/asia/taiwan/) OpenStreetMap 提取文件，并使用 [OpenStreetMap 海岸水面数据](https://osmdata.openstreetmap.de/data/water-polygons.html)。

© [OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright)，地图数据按 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) 提供。数据快照未包含离线路名和兴趣点。

This repository distributes the offline cruise map packages for PortableCast. Use the province download option in the app, or import a `.pcmap` from Releases.
