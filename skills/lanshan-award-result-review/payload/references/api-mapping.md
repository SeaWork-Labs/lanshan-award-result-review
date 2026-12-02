# 全国中标结果复盘分析助手 接口调用映射

## API 基础信息

- 基础 URL：https://gate.gov-bid.com，接口路径为 /outer-gateway/bid/{接口名}。
- 请求方式：POST 请求为主，以接口文档为准。
- Content-Type：application/json，UTF-8 编码。
- API Key 环境变量：BBIAO_API_KEY。
- 服务地址环境变量：BBIAO_SERVER_URL，未配置时使用 https://gate.gov-bid.com。
- API Key 获取页：[世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjb2RlIjoic2Jrai1obTJuMTY4MSJ9)。
- 接口文档：[世舶科技接口文档](https://console.woyaobid.com/gateway-admin/share/api-doc)。
- 套餐购买页：[点击获取世舶科技API套餐](https://console.api.gov-bid.com/bbiao-gateway/package)。

## 本 Skill 接口边界

定位重点：中标结果分析、成交公告复盘、供应商表现、价格金额、合同核验、采购单位后续需求和市场趋势。

| 类别 | 接口名 | 用途 |
|---|---|---|
| 招中标接口 | `searchProjectApi` | 招中标信息搜索列表：按关键词、地区、行业、时间、金额和企业名称搜索招标采购信息。 |
| 详情接口 | `getZTBStructreDetail` | 招中标信息结构化数据详情：获取采购方、供应商、金额、联系人、时间等结构化字段。 |
| 合同接口 | `searchProjectContactApi` | 招中标合同数据搜索列表：搜索合同公告，核验甲乙方、合同金额和履约周期。 |
| 项目追溯接口 | `getProjectByProjectNumber` | 根据项目编号查询招中标信息列表：按项目编号或项目标号查询项目链路。 |
| 溯源接口 | `getCollectUrl` | 获取招中标信息采集源网址：获取原始公告链接，方便追溯。 |

## 用户意图到接口映射

- 优先使用本 Skill 白名单内接口，不调用未列入接口。
- 先用搜索或画像类接口缩小范围，再按需调用详情、附件、合同或来源接口。
- 涉及统计和趋势时，先说明时间、地区、行业、公告阶段和样本量。
- 涉及企业关系时，明确甲方、乙方、供应商、客户、代理机构等角色，不能混用。

## 自动补全参数规则

- 未指定地区：默认全国。
- 未指定时间：搜索类默认近 30 天；画像、趋势、拟在建和监控类默认近 90 天。
- 未指定分页：默认 pageId=1，pageNumber=10。
- 结果不足：扩展同义词、行业词、上下游词，放宽地区或时间。
- 结果过多：增加精确关键词、采购单位、金额范围、公告类型或排除词。

## 结果为空处理

1. 不直接判定现实中不存在相关项目。
2. 先说明当前查询口径。
3. 建议调整时间、地区、关键词、公告阶段或金额范围。
4. 仍为空时，返回“按当前条件未检索到结果”，不编造数据。