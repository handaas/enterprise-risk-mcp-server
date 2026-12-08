# 企业风险监测

[该MCP服务提供全面的企业风险分析功能，包括严重违法记录查询、动产抵押信息、失信被执行人、经营异常、行政处罚等风险信息查询，帮助用户进行企业合规风险评估。](https://www.handaas.com/)

## 主要功能

- 🔍 企业关键词模糊搜索
- ⚠️ 严重违法记录查询
- 🏦 动产抵押信息查询
- 📋 失信被执行人查询
- 🚫 经营异常名录查询
- 💰 行政处罚信息查询
- ⚖️ 司法案件信息查询
- 🧾 企业欠税公告查询
- ⚖️ 企业破产重整记录查询
- 🌐 企业对外投资与子公司穿透查询
- 🕸️ 企业四级股权与对外投资穿透图谱
- 📰 企业新闻舆情明细按情感筛选查询
- 📊 企业新闻舆情声量与情感趋势统计

## 环境要求

- Python 3.10+
- 依赖包：python-dotenv, requests, mcp

## 本地快速启动

### 1. 克隆项目
```bash
git clone https://github.com/handaas/enterprise-risk-insight-mcp-server
cd enterprise-risk-insight-mcp-server
```

### 2. 创建虚拟环境&安装依赖

```bash
python -m venv mcp_env && source mcp_env/bin/activate
pip install -r requirements.txt
```

### 3. 环境配置

复制环境变量模板并配置：

```bash
cp .env.example .env
```

编辑 `.env` 文件，配置以下环境变量：

```env
INTEGRATOR_ID=your_integrator_id
SECRET_ID=your_secret_id
SECRET_KEY=your_secret_key
```

### 4. streamable-http启动服务

```bash
python server/mcp_server.py streamable-http
```

服务将在 `http://localhost:8000` 启动。

#### 支持启动方式 stdio 或 sse 或 streamable-http

### 5. Cursor / Cherry Studio MCP配置

```json
{
  "mcpServers": {
    "enterprise-risk-mcp-server": {
      "type": "streamableHttp",
      "url": "http://127.0.0.1:8000/mcp"
    }
  }
}
```

## STDIO版安装部署

### 设置Cursor / Cherry Studio MCP配置

```json
{
  "mcpServers": {
    "enterprise-risk-mcp-server": {
      "command": "uv",
      "args": ["run", "mcp", "run", "{workdir}/server/mcp_server.py"],
      "env": {
        "PATH": "{workdir}/mcp_env/bin:$PATH",
        "PYTHONPATH": "{workdir}/mcp_env",
        "INTEGRATOR_ID": "your_integrator_id",
        "SECRET_ID": "your_secret_id",
        "SECRET_KEY": "your_secret_key"
      }
    }
  }
}
```

## 使用官方Remote服务

### 1. 直接设置Cursor / Cherry Studio MCP配置

```json
{
  "mcpServers": {
    "handaas-ent-mcp-server":{
      "type": "streamableHttp",
      "url": "https://mcp.handaas.com/enterprise/risk_insight?token={token}"  
      }
  }
}
```

### 注意：integrator_id、secret_id、secret_key及token需要登录 https://www.handaas.com/ 进行注册开通平台获取


## 可用工具

本服务共提供 **17 个工具**：

| 序号 | 工具英文名 | 工具中文名 | 核心说明 |
| ---: | --- | --- | --- |
| 1 | `risk_insight_fuzzy_search` | 关键词查询企业 | 企业模糊查询工具： |
| 2 | `risk_insight_serious_violations` | 严重违法 | 查询企业被列入严重违法失信企业名单的原因、决定机关与当前状态 |
| 3 | `risk_insight_chattel_mortgage` | 动产抵押 | 查询企业机器设备、存货等动产抵押登记状态、担保金额与抵押权人 |
| 4 | `risk_insight_court_hearings` | 开庭公告 | 查询企业作为原告或被告涉及的开庭公告案由、法院与开庭时间 |
| 5 | `risk_insight_litigation_risk_profile` | 法律诉讼风险概况 | 汇总法院公告、立案、开庭、裁判文书、被执行人、失信与限高等诉讼风险记录 |
| 6 | `risk_insight_court_announcements` | 法院公告 | 查询特定企业在法院公告中的相关信息，包括庭审地点、当事人、案由等细节，并以列表形式呈现 |
| 7 | `risk_insight_intellectual_property_pledge` | 知识产权出质 | 检索并返回某企业的知识产权出质信息，包括出质数量、相关列表及详细信息，如出质人、质权人、登记期… |
| 8 | `risk_insight_penalties` | 行政处罚 | 查询企业受到的监管行政处罚事由、处罚结果、决定机关与日期 |
| 9 | `risk_insight_business_anomalies` | 经营异常 | 查询企业被列入及移出经营异常名录的原因、日期与作出决定机关 |
| 10 | `risk_insight_consumption_restrictions` | 限制高消费 | 功能是查询特定企业或其负责人是否存在限制高消费的司法记录，输出结果包括立案时间、案号、执行法院… |
| 11 | `enterprise_risk_insight_score` | 企业风险评分 | 传入企业全称来查询某一家企业风险评分以及风险等级，并且列出详细的评分情况，用于企业入驻风险审核… |
| 12 | `risk_insight_tax_arrears` | 欠税公告 | 查询企业欠税公告记录，包括欠税税种、欠税余额、当前新发生欠税、发布税务机关、当前/历史状态与发… |
| 13 | `risk_insight_bankruptcy` | 破产重整 | 查询企业破产重整记录（案件数量、破产重整明细、申请/被申请人、经办法院、管理人、公开日期） |
| 14 | `risk_insight_enterprise_invest_info` | 对外投资 | 查询企业控股及参股子公司清单、持股比例、认缴金额与经营状态 |
| 15 | `risk_insight_four_level_graph` | 企业四级图谱 | 一次性获取向上四级股东与向下四级对外投资结构，辅助关联关系排查 |
| 16 | `risk_insight_news_list` | 新闻舆情明细 | 按正面、中性、负面情感标签分页检索企业新闻舆情原文摘要与来源 |
| 17 | `risk_insight_news_stats` | 新闻舆情统计 | 统计企业正负面舆情占比、月度声量波动趋势及高频敏感议题标签 |

### 1. risk_insight_fuzzy_search
**功能**: 企业关键词模糊查询

根据提供的企业名称、人名、品牌、产品、岗位等关键词模糊查询相关企业列表。

**参数**:
- `matchKeyword` (必需): 匹配关键词
- `pageIndex` (可选): 分页开始位置
- `pageSize` (可选): 分页结束位置

**返回值**:
- `total`: 总数

### 2. risk_insight_serious_violations
**功能**: 严重违法记录查询

查询某一家企业在政府监管下的严重违法记录，包括严重违法的详细信息和处理状态。

**参数**:
- `matchKeyword` (必需): 企业名称/注册号/统一社会信用代码/企业id
- `keywordType` (可选): 主体类型枚举

**返回值**:
- `illegalCount`: 严重违法数量
- `illegalInfoList`: 严重违法列表
  - `createAuthority`: 做出决定机关（列入）
  - `createDate`: 列入日期
  - `createReason`: 列入原因
  - `removeAuthority`: 做出决定机关（移除）
  - `removeDate`: 移除日期
  - `type`: 类别
  - `removeReason`: 移除原因

### 3. risk_insight_chattel_mortgage
**功能**: 动产抵押信息查询

查询企业的动产抵押信息，提供有关动产抵押的详细数据，包括抵押的数量、列表信息以及相关主体和债权信息。

**参数**:
- `matchKeyword` (必需): 企业名称/注册号/统一社会信用代码/企业id
- `keywordType` (可选): 主体类型枚举

**返回值**:
- `mortgageCount`: 动产抵押数量
- `mortgageInfoList`: 动产抵押列表
  - `authority`: 登记机关
  - `mortgageId`: 登记编号
  - `date`: 登记日期
  - `amount`: 被担保债权数额
  - `publicationDate`: 公示日期
  - `term`: 债务人履行债务的期限
  - `type`: 种类
  - `guaranteedCreditorInfo`: 被担保主债券信息
  - `mortgageeList`: 抵押权人信息
  - `pawnList`: 抵押物信息
  - `revokeInfo`: 注销信息

### 4. risk_insight_court_hearings
**功能**: 法院开庭公告查询

查询与给定企业相关的开庭公告信息，提供详细的庭审和公告细节。

**参数**:
- `matchKeyword` (必需): 企业名称/注册号/统一社会信用代码/企业id
- `pageIndex` (可选): 页码
- `pageSize` (可选): 分页大小
- `keywordType` (可选): 主体类型枚举

**返回值**:
- `total`: 总数
- `resultList`: 列表结果
  - `address`: 庭审地点
  - `caseReason`: 案由
  - `date`: 开庭日期
  - `publishPage`: 公告版面
  - `publishDate`: 公告日期
  - `publishUnit`: 开庭法院
  - `caseType`: 公告类型
  - `relatedCaseNumber`: 案号
  - `caseId`: 开庭公告id
  - `caseRelatedPerson`: 当事人

### 5. risk_insight_litigation_risk_profile
**功能**: 诉讼风险画像查询

查询企业的法律诉讼风险情况，输出包括法院公告、立案公告、开庭公告、裁判文书、被执行人、失信被执行人和限制高消费等信息。

**参数**:
- `matchKeyword` (必需): 企业名称/注册号/统一社会信用代码/企业id
- `keywordType` (可选): 主体类型枚举

**返回值**:
- `caList`: 法院公告列表
- `caTotal`: 法院公告总数
- `caLianTotal`: 立案公告总数
- `caLianList`: 立案公告列表
- `caKaitingTotal`: 开庭公告总数
- `caKaitingList`: 开庭公告列表
- `jdTotal`: 裁判文书总数
- `jdList`: 裁判文书列表
- `enforcementList`: 被执行人列表
- `edTotal`: 失信被执行人总数
- `edList`: 失信被执行人列表
- `enforcementTotal`: 被执行人总数
- `limitedTotal`: 限制高消费总数
- `limitedList`: 限制高消费列表

### 6. risk_insight_court_announcements
**功能**: 法院公告查询

查询特定企业在法院公告中的相关信息，包括庭审地点、当事人、案由等细节。

**参数**:
- `matchKeyword` (必需): 企业名称/注册号/统一社会信用代码/企业id
- `pageIndex` (可选): 页码
- `pageSize` (可选): 分页大小
- `keywordType` (可选): 主体类型枚举

**返回值**:
- `total`: 总数
- `resultList`: 列表结果
  - `caseType`: 公告类型
  - `date`: 开庭日期
  - `caseRelatedPerson`: 当事人
  - `address`: 庭审地点
  - `publishDate`: 公告日期
  - `publishUnit`: 开庭法院
  - `caseReason`: 案由
  - `relatedCaseNumber`: 案号
  - `publishPage`: 公告版面
  - `caseId`: 法院公告id

### 7. risk_insight_intellectual_property_pledge
**功能**: 知识产权出质查询

检索并返回某企业的知识产权出质信息，包括出质数量、相关列表及详细信息。

**参数**:
- `matchKeyword` (必需): 企业名称/注册号/统一社会信用代码/企业id
- `keywordType` (可选): 主体类型枚举

**返回值**:
- `iprPledgeCount`: 知识产权出质数量
- `iprPledgeList`: 知识产权出质列表
  - `iprName`: 知识产权名称
  - `iprPledgePeriod`: 质权登记期限
  - `iprPledgePublicDate`: 知识产权公示日期
  - `iprPledgeeName`: 知识产权质权人
  - `iprRegisterNum`: 知识产权登记编号
  - `iprPledgorName`: 知识产权出质人
  - `iprType`: 知识产权种类
  - `iprPledgeRevokeDate`: 知识产权注销日期
  - `iprPledgeRevokeReason`: 知识产权注销原因
  - `iprStatus`: 知识产权状态

### 8. risk_insight_penalties
**功能**: 行政处罚查询

查询某一企业的行政处罚记录，包括处罚的详细信息。

**参数**:
- `matchKeyword` (必需): 企业名称/注册号/统一社会信用代码/企业id
- `keywordType` (可选): 主体类型枚举

**返回值**:
- `taxPenaltyCount`: 税务行政处罚数量
- `taxPenaltyList`: 税务行政处罚列表
  - `penaltyDate`: 处罚日期
  - `penaltyAmount`: 处罚金额
  - `penaltyReason`: 处罚事由
  - `penaltyType`: 处罚类型
  - `penaltyAuthority`: 处罚机关
  - `penaltyDecisionNumber`: 处罚决定书文号
  - `legalBasis`: 法律依据
  - `penaltyStatus`: 处罚状态

### 9. risk_insight_business_anomalies
**功能**: 经营异常查询

查询企业的经营异常信息，包括异常数量及详细列表信息。

**参数**:
- `matchKeyword` (必需): 企业名称/注册号/统一社会信用代码/企业id
- `keywordType` (可选): 主体类型枚举

**返回值**:
- `anomalyCount`: 经营异常数量
- `anomalyList`: 经营异常列表
  - `removeAuthority`: 移出决定机关
  - `createDate`: 列入日期
  - `removeDate`: 移出日期
  - `createReason`: 列入经营异常名录原因
  - `removeReason`: 移出经营异常名录原因
  - `createAuthority`: 列入决定机关

### 10. risk_insight_consumption_restrictions
**功能**: 限制高消费查询

查询特定企业或其负责人是否存在限制高消费的司法记录。

**参数**:
- `matchKeyword` (必需): 企业名称/注册号/统一社会信用代码/企业id
- `pageIndex` (可选): 页码
- `keywordType` (可选): 主体类型枚举
- `pageSize` (可选): 分页大小

**返回值**:
- `total`: 总数
- `resultList`: 列表结果
  - `efCaseCreateTime`: 立案时间
  - `efCaseNumber`: 案号
  - `efLimitedApplicant`: 申请人
  - `efExecutiveCourt`: 执行法院
  - `efLimitedPersonCasePublishTime`: 发布日期
  - `efLimitedPersonName`: 限制消费人员
  - `efLimitedPersonProvince`: 省份

### 11. enterprise_risk_insight_score
**功能**: 企业风险评分查询

通过传入企业全称来查询某一家企业风险评分以及风险等级，并且列出详细的评分情况，用于企业入驻风险审核等场景。如果没有企业全称则先调取企业模糊查询工具获取企业全称。

**参数**:
- `matchKeyword` (必需): 企业名称/注册号/统一社会信用代码/企业id，如果没有企业全称则先调取企业模糊查询工具获取企业全称
- `keywordType` (可选): 主体类型枚举（name：企业名称，nameId：企业id，regNumber：注册号，socialCreditCode：统一社会信用代码）

**返回值**:
- `riskReason`: 风险原因列表
- `riskScore`: 风险评分
- `riskLevel`: 风险等级

### 12. risk_insight_tax_arrears
**功能**: 企业欠税公告查询

查询企业欠税公告记录，包括欠税税种、欠税余额、当前新发生欠税、发布税务机关、当前/历史状态与发布时间。

**参数**:
- `matchKeyword` (必需): 匹配关键词 - 企业名称/注册号/统一社会信用代码/企业id
- `pageIndex` (可选): 页码 - 从1开始，默认1
- `pageSize` (可选): 分页大小 - 一页最多获取50条数据，默认10
- `keywordType` (可选): 主体类型 - name：企业名称，nameId：企业id，regNumber：注册号，socialCreditCode：统一社会信用代码

**返回值**:
- `total`: 总数
- `resultList`: 欠税公告明细列表

### 13. risk_insight_bankruptcy
**功能**: 企业破产重整记录查询

查询企业破产重整记录，包含案件数量、申请人/被申请人、经办法院、管理人及公开日期等信息。

**参数**:
- `matchKeyword` (必需): 匹配关键词 - 企业名称/注册号/统一社会信用代码/企业id
- `keywordType` (可选): 主体类型 - name：企业名称，nameId：企业id，regNumber：注册号，socialCreditCode：统一社会信用代码

**返回值**:
- 企业破产重整案件统计及明细列表

### 14. risk_insight_enterprise_invest_info
**功能**: 对外投资

查询企业对外投资信息，返回被投资企业名称、统一社会信用代码、持股比例、认缴出资额、法定代表人与经营状态，用于集团子公司归集与关联排查。

**参数**:
- `keyword` (必需): 企业全称

**返回值**:
- `total`: 对外投资企业总数
- `resultList`: 对外投资列表（含被投资企业名称、持股比例、认缴金额、成立日期与经营状态等）

### 15. risk_insight_four_level_graph
**功能**: 企业四级图谱

一次性查询企业向上四级股东（工商公示及最新公示）与向下四级对外投资穿透图谱，用于集团股权结构梳理与关联主体核查。

**参数**:
- `matchKeyword` (必需): 企业名称、企业ID、注册号或统一社会信用代码
- `keywordType` (可选): 主体类型枚举（name/nameId/regNumber/socialCreditCode），默认 name

**返回值**:
- `calHolderList`: 工商公示股东多级穿透树
- `calStockHolderList`: 最新公示股东多级穿透树
- `calInvestList`: 对外投资多级穿透树
- `isHolderOverLength` / `isInvestOverLength`: 列表是否超长截断标记

### 16. risk_insight_news_list
**功能**: 新闻舆情明细

按企业标识与指定情感类别（负面/正面/中性）分页查询企业新闻舆情明细，返回新闻标题、简介、来源、发布时间、原文链接与关联企业。

**参数**:
- `matchKeyword` (必需): 匹配关键词 - 企业名称/注册号/统一社会信用代码/企业id，如果没有企业全称则先调取fuzzy_search接口获取企业全称。
- `keywordType` (可选): 主体类型 - 主体类型枚举（name：企业名称，nameId：企业id，regNumber：注册号，socialCreditCode：统一社会信用代码)
- `pageIndex` (可选): 页码 - 默认从1开始
- `pageSize` (可选): 分页大小 - 一页最多获取50条数据，范围 1-50
- `sentimentLabel` (可选): 舆情类别 - 舆情类别枚举（0：负面，1：正面，2：中性，3：未知）

**返回值**:
- `total`: 新闻舆情总数
- `resultList`: 舆情明细列表（含 `newsTitle`、`newsBrief`、`newsSource`、`newsPublishTime`、`newsLink`、`sentimentLabel`、`relatedEnterprises` 等）

### 17. risk_insight_news_stats
**功能**: 新闻舆情统计

查询企业新闻舆情统计概况，返回总声量、正面/中性/负面情感分布、时间维度舆情趋势与高频议题分类，用于量化评估声誉风险走势。

**参数**:
- `matchKeyword` (必需): 匹配关键词 - 企业名称/注册号/统一社会信用代码/企业id，如果没有企业全称则先调取fuzzy_search接口获取企业全称。
- `keywordType` (可选): 主体类型 - 主体类型枚举（name：企业名称，nameId：企业id，regNumber：注册号，socialCreditCode：统一社会信用代码)

**返回值**:
- 新闻总声量及正面/中性/负面情感分布统计
- 时间趋势统计与舆情主题标签分布

## 使用场景

1. **金融贷款审批**: 银行或金融机构评估借款企业的合规风险
2. **企业尽职调查**: 投资者或合作伙伴获取目标企业的合规历史
3. **招聘背景调查**: 人力资源部门考察候选公司的背景和合法性
4. **监管合规**: 政府监管机构进行企业合规监督和处罚决策
5. **商业风险管理**: 企业在商业合作前进行风险评估
6. **法律尽职调查**: 律师事务所进行企业法律风险评估

## 使用注意事项

1. **企业全称要求**: 在调用需要企业全称的接口时，如果没有企业全称则先调取risk_insight_fuzzy_search接口获取企业全称
2. **数据时效性**: 风险信息会随时更新，建议定期查询获取最新状态
3. **综合评估**: 建议结合多个维度的风险信息进行综合评估
4. **法律合规**: 使用风险信息时需遵守相关法律法规和隐私保护要求

## 使用提问示例

### risk_insight_fuzzy_search (企业关键词模糊搜索)
1. 帮我查找包含"腾讯"关键词的企业信息
2. 搜索与"阿里"相关的企业列表
3. 查询名称中包含"抖音"的公司

### risk_insight_serious_violations (严重违法记录查询)
1. 查询腾讯科技有限公司的严重违法记录
2. 检查抖音是否有严重违法情况
3. 阿里巴巴集团的违法记录有哪些？

### risk_insight_chattel_mortgage (动产抵押信息查询)
1. 查询腾讯的动产抵押信息
2. 阿里巴巴是否有动产抵押记录？
3. 检查抖音的抵押担保情况

### risk_insight_court_hearings (法院开庭公告查询)
1. 查询腾讯相关的开庭公告信息
2. 阿里巴巴最近有哪些法院开庭公告？
3. 检查抖音的庭审信息

### risk_insight_litigation_risk_profile (诉讼风险画像查询)
1. 分析腾讯的整体诉讼风险情况
2. 阿里巴巴的法律风险画像如何？
3. 抖音的司法风险评估

### risk_insight_court_announcements (法院公告查询)
1. 查询腾讯在法院公告中的信息
2. 阿里巴巴有哪些法院公告记录？
3. 检查抖音的法院公告情况

### risk_insight_intellectual_property_pledge (知识产权出质查询)
1. 查询腾讯的知识产权出质情况
2. 阿里巴巴是否有知识产权质押？
3. 抖音的知识产权抵押信息

### risk_insight_tax_penalties (税务行政处罚查询)
1. 查询腾讯的税务处罚记录
2. 阿里巴巴是否有税务违法处罚？
3. 检查抖音的税务合规情况

### risk_insight_business_anomalies (经营异常查询)
1. 查询腾讯是否被列入经营异常名录
2. 阿里巴巴的经营异常情况如何？
3. 抖音有经营异常记录吗？

### risk_insight_consumption_restrictions (限制高消费查询)
1. 查询腾讯及其高管是否有限制消费令
2. 阿里巴巴的高管有限制高消费记录吗？
3. 检查抖音的限制消费情况

### enterprise_risk_insight_score (企业风险评分查询)
1. 查询腾讯科技有限公司的风险评分和等级
2. 分析阿里巴巴集团的整体风险评分情况
3. 抖音的企业风险评分是多少？
4. 评估某企业的入驻风险等级

### risk_insight_tax_arrears (企业欠税公告查询)
1. 查询某企业是否存在欠税公告记录

### risk_insight_bankruptcy (企业破产重整记录查询)
1. 查询某企业是否有破产重整案件信息
