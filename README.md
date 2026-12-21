# 苹果兔职达

中国外企、央企与实习官方招聘静态网站。

固定网址：https://simba1650.github.io/apple-bunny-jobs-site/

网页数据由本仓库的定时任务从固定的 [Vercel 生产站](https://apple-bunny-official-jobs.vercel.app/) 同步；每日更新时间以网页显示的 `generatedAt` 为准。GitHub 定时任务可能延迟；两站更新时间不同时，请以较新的已核验快照为准。可通过[公开岗位数据](https://simba1650.github.io/apple-bunny-jobs-site/data/site-data.json)核对完整岗位数与更新时间。企业目录入口不代表该企业有已核验的在招岗位。

岗位首次在完整扫描中缺失时标记为 `MISSING`，连续两次完整扫描均未发现才标记为 `CLOSED`。扫描失败不计入次数。两种状态均不在首页展示。

只需查看更新时间时，可打开[快照摘要](https://simba1650.github.io/apple-bunny-jobs-site/site-data-meta.json)，查看 generatedAt 字段。时间末尾的 Z 表示 UTC，北京时间需加 8 小时。

核对具体岗位时，请查看该岗位的 `last_checked`。`generatedAt` 记录整份数据的生成时间，未扫描企业的岗位仍保留上次核验时间。

统计公开数据中的在招数时，仅计入 `NEW`、`ACTIVE`、`UPDATED`。实习岗位同时属于对应的企业板块，汇总时请避免重复计算。

同一企业的同一岗位编号重新出现在官网时，原记录可恢复展示。恢复在招的岗位不计入新增数，因此在招数也会随恢复和暂时缺失而变化。

跨批次比较时，请用企业编号 `company_id` 和官网岗位编号 `source_job_id` 的组合识别岗位。不同企业可能使用相同的岗位编号。
