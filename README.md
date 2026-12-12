# 省羊毛 · ShengYangMao

一个能追到官方原文的优惠与免费资源目录。可以按地区、门槛和到期时间寻找活动，收藏感兴趣的项目，或将截止日导出为 `.ics` 日历。

[活动数据](data/catalog.json) · [信源目录](data/sources.json) · [投稿或反馈失效](https://github.com/clickyotter/shengyangmao/issues) · [MIT](LICENSE)

当前托管实例需要登录授权。公开仓库提供源码和数据，可按下方步骤在本地浏览。

## 如何判断一条信息能不能用

1. 在详情页查看适用地区、资格、消费门槛和截止日期，再打开官方原文。
2. 区分「已核对规则」和「只确认官方入口」。未复核超过 7 天会显示待复核，过期状态由截止时间决定。
3. 到官方渠道确认个人资格与剩余名额。本机收藏、参与标记和日历提醒都不会代为领取。

## 本地运行

使用 Node.js 22.13+ 和 npm。前端使用 React、TypeScript、Vinext / Vite，部署目标为 Cloudflare Worker。

```sh
git clone https://github.com/clickyotter/shengyangmao.git
cd shengyangmao
npm ci
node scripts/validate-data.mjs
npm run dev
```

访问终端显示的地址。构建前运行 `npx tsc --noEmit` 与 `npm run build`。复用 Sites 配置时，将 `.openai/hosting.json` 中的项目标识换成自己的。GitHub 推送不会自动重新发布该实例。

## 维护目录

| 文件 | 更新规则 |
| --- | --- |
| [data/catalog.json](data/catalog.json) | 活动的权威数据。核对日期只能由人工复核更新。 |
| [data/sources.json](data/sources.json) | 记录官方信源与社区线索。社区消息要回溯到官方依据。 |
| [public/data](public/data/) | 与数据目录同步的静态副本。更新后重新部署。 |
| [巡检工作流](.github/workflows/source-check.yml) | 计划在北京时间每天 10 点、相关文件更新或手动触发时检查公开页面。 |

巡检记录响应状态、时间与 SHA-256。HTTP 成功仅说明当次可达，页面摘要变化也可能来自动态内容。`/api/source-health` 展示巡检记录，`/api/catalog` 提供结构化目录。巡检不会延长有效期或更新人工核验时间。

## 提交线索

请提供官方原文、核对日期、参与地区、费用和限制。不要上传手机号、卡号、证件、私人额度或 API Key。请勿提交需要规避访问控制、拉人头或违规套现的活动。

代码遵循 [MIT](LICENSE)。第三方商标、活动与模板保留各自权利，详见 [vendor](vendor/) 和 [构建插件许可](scripts/vite/sites-vite-plugin.LICENSE)。
