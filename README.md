# intel-radar-snapshot

Intel Radar（API Radar / Reset Radar / Free Radar）三个情报 Space 的 iPhone Scriptable 小组件数据快照。

- `snapshot.json`：小组件读取的唯一数据文件，每 30 分钟由同步任务自动更新。
- 数据来源：三个 Space 的生产导出（中转站排名、额度重置情报、免费福利），只含公开情报聚合数据。
- 不含任何账户信息、API Key、邮箱、Token 或其他隐私数据。
- 小组件通过 jsDelivr CDN 读取：https://cdn.jsdelivr.net/gh/6666644444/intel-radar-snapshot@main/snapshot.json

本仓库内容由自动化任务生成，请勿手动编辑 `snapshot.json`。
