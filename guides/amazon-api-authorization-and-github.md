# 亚马逊 SP-API、Amazon Ads API 授权与 GitHub 部署手册

更新日期：2026-11-27（北京时间）。适用于自营店铺和多客户集成。下文以美国站的公开端点和 Marketplace ID 示范配置。部署时请按目标站点和广告账户填写相应值。

## 1. 先确认需要授权什么

| 项目 | SP-API | Amazon Ads API（ADS-API） |
| --- | --- | --- |
| 用途 | 店铺销售、订单指标、商品目录、库存等，按操作和角色开放 | 广告活动、关键词、投放管理和广告归因报表 |
| 只读验证示例 | Sales API 的订单指标，另有商品目录查询 | Sponsored Products 活动报表和商品日度报表 |
| 管理入口 | [Solution Provider Portal](https://solutionproviderportal.amazon.com/) · [美国站 Seller Central](https://sellercentral.amazon.com/) | [Amazon Ads API 申请入口](https://advertising.amazon.com/about-api) · [广告控制台](https://advertising.amazon.com/) · [LWA 开发控制台](https://developer.amazon.com/loginwithamazon/console/site/lwa/overview.html) |
| 自营账户的授权 | 注册 Private 应用，在后台对目标卖家账户自授权 | 申请 Ads API 权限，使用获批的 LWA 应用让广告账户用户同意 OAuth 授权 |
| 运行时需要 | SP 的 Client ID、Client Secret、Refresh Token、Marketplace ID | Ads 的 Client ID、Client Secret、Refresh Token、Profile ID |
| 美国站 API 地址 | `https://sellingpartnerapi-na.amazon.com` | `https://advertising-api.amazon.com` |
| 普通请求认证 | `x-amz-access-token: ACCESS_TOKEN` | `Authorization: Bearer ACCESS_TOKEN`，以及客户端 ID 和相应的 Profile 请求头 |

两套 API 都使用 Login with Amazon（LWA）换取 Access Token，部署时为两套 API 分别保存凭证。Marketplace ID 标识销售站点，Profile ID 标识广告档案，ASIN 标识商品，Seller ID 标识卖家。把这些 ID 混填时，典型结果是权限错误、无数据或查错账户。 [SP-API 开发者入门](https://developer-docs.amazon.com/sp-api/docs/onboarding-overview) · [Ads 授权指南](https://advertising.amazon.com/API/docs/en-us/guides/account-management/authorization/authorization-grants)

## 2. SP-API 授权

### 2.1 自营店铺使用 Private 应用

1. 用目标店铺的 **Primary User（主账号）** 登录美国站 Seller Central。自用卖家应用需要专业销售账户。进入 **Apps & Services → Develop Apps**，或从 Solution Provider Portal 进入开发者控制台。首次接入时，先填开发者资料、完成所要求的验证，并申请应用需要的角色。
2. 在 Developer Central 选择 **Add new app client**，填写应用名，选择适用于自家账户的 **Private** 应用和生产环境。只添加业务实际需要、且开发者资料已获批的角色。调用销售指标时，按 Amazon 的角色映射核对 `getOrderMetrics` 所需角色。商品目录工作流也要按同一映射核对 `getCatalogItem` 的角色。
3. 保存后，从应用的 **LWA credentials / View** 取得 Client ID 和 Client Secret，分别对应 `SP_CLIENT_ID` 和 `SP_CLIENT_SECRET`。复制时确认来自同一个应用。
4. 在应用的 **Manage Authorizations → Authorize app** 中选择目标卖家账户。多地区合并账户逐个核对。Private 应用可在 Draft 状态完成自授权。将生成的 Refresh Token 保存为 `SP_REFRESH_TOKEN`。
5. 设置目标 Marketplace ID。美国站是 `ATVPDKIKX0DER`。先跑销售指标或商品目录查询，确认 Token 可用、角色获准且查的是美国站。能换 Access Token 只能证明凭证有效，真实 API 请求才能验证操作角色和账户范围。

[注册总览](https://developer-docs.amazon.com/sp-api/docs/sp-api-registration-overview) · [注册应用](https://developer-docs.amazon.com/sp-api/docs/registering-your-application) · [Private 应用自授权](https://developer-docs.amazon.com/sp-api/docs/self-authorization) · [角色映射](https://developer-docs.amazon.com/sp-api/docs/role-mappings) · [销售指标操作参考](https://developer-docs.amazon.com/sp-api/reference/getordermetrics) · [商品目录操作参考](https://developer-docs.amazon.com/sp-api/reference/getcatalogitem) · [Marketplace ID 列表](https://developer-docs.amazon.com/sp-api/docs/marketplace-ids)

### 2.2 多客户使用 Public 应用

给外部卖家提供集成时，按 Amazon 公共开发者和 Appstore 审核流程注册 Public 应用，并实现服务端 OAuth。卖家可从 Appstore 或你的站点发起授权。

1. 注册应用时填写 OAuth Login URI 和 Redirect URI，部署 HTTPS 后端。Login URI 负责关联你系统中的登录用户，Redirect URI 接收最终授权结果。
2. 美国站站点发起的授权入口如下。将占位符替换为真正的 SP 应用 ID 和当前会话生成的随机值，对参数做 URL 编码。草稿测试按官方文档使用 `version=beta`，正式发布移除该参数。

   ```text
   https://sellercentral.amazon.com/apps/authorize/consent?application_id=YOUR_SP_APPLICATION_ID&state=YOUR_RANDOM_STATE
   ```
3. 按官方流程处理登录跳转。收到 `amazon_callback_uri`、`amazon_state`、`selling_partner_id` 后，关联登录用户，验证 Amazon 回调 URL 和会话，再向 Amazon 回传 `amazon_state`、你生成的 `state` 和需要的 `redirect_uri`。
4. 最终回调收到 `state`、`selling_partner_id`、`spapi_oauth_code`。验证一次性 `state`，在后端于 5 分钟内用 `grant_type=authorization_code` 换 Token。表单里的 `code` 值就是 `spapi_oauth_code`，另传一致的 `redirect_uri`、Client ID 和 Client Secret。
5. 按客户加密存储 Refresh Token，记录卖家 ID、区域和授权日期，并安排公共应用的年度重新授权。多客户 Token 存储和 HTTPS 回调由后端承担，GitHub Actions 可继续负责定时任务。

[官网授权流程](https://developer-docs.amazon.com/sp-api/docs/website-authorization-workflow) · [开发者入门与续期](https://developer-docs.amazon.com/sp-api/docs/onboarding-overview)

### 2.3 运行时调用

向 `https://api.amazon.com/auth/o2/token` 发 POST，请求类型 `application/x-www-form-urlencoded`，表单字段为 `grant_type=refresh_token`、`refresh_token`、`client_id`、`client_secret`。读取响应中的 `access_token` 和 `expires_in`，运行时按有效期刷新。普通 SP-API 调用把新 Token 放到 `x-amz-access-token`。本手册的只读调用走 LWA。若扩展到受限操作或无需卖家授权的操作，按操作文档配置受限角色和 RDT，或走 `client_credentials` 与对应 scope。 [SP-API 连接指南](https://developer-docs.amazon.com/sp-api/docs/connecting-to-the-selling-partner-api)

美国站销售测试使用 `GET /sales/v1/orderMetrics`，带 `marketplaceIds=ATVPDKIKX0DER`、`interval=开始时间--结束时间`、`granularity=Day` 和适用的 `granularityTimeZone`。商品目录验证可用 `GET /catalog/2022-04-01/items/{asin}`，附同一站点的 `marketplaceIds`。目录接口验证的是 ASIN 目录信息。需要确认自家 SKU、在售状态时，另查 Listings Items API。 [Sales API](https://developer-docs.amazon.com/sp-api/reference/getordermetrics) · [Catalog Items API](https://developer-docs.amazon.com/sp-api/reference/getcatalogitem) · [Listings Items API](https://developer-docs.amazon.com/sp-api/reference/getlistingsitem)

## 3. Amazon Ads API 授权

### 3.1 申请 API 访问并准备 LWA 应用

1. 从 [Amazon Ads API 官方入口](https://advertising.amazon.com/about-api) 进入申请。自家品牌和自家广告账户按直接广告主的入口办理，对外服务按适用的合作方入口办理。填写业务用途、账户和需要的能力，按页面提示完成审核及客户端关联。
2. 在 [Login with Amazon 控制台](https://developer.amazon.com/loginwithamazon/console/site/lwa/overview.html) 创建或选用 Ads 申请对应的 Security Profile，在 **Web Settings** 配置 **Allowed Return URLs**。例如部署一个你控制的 HTTPS 回调 `https://your-domain.example/oauth/amazon-ads/callback`。域名、路径、端口和尾部斜杠保持一致。确认获批 Ads 权限的 Client ID 与这里使用的一致。
3. 准备能访问目标广告账户的 Amazon 登录用户。授权时确认使用该用户，尤其注意同一浏览器已经登录其他 Amazon 账号的情况。API 审批和用户同意是两道独立步骤。

### 3.2 打开授权链接并换取 Refresh Token

1. 在后端为当前用户生成随机一次性 `state`，保存到短期会话。对下面链接的参数逐项 URL 编码，替换占位符后由广告账户用户在浏览器打开。

   ```text
   https://www.amazon.com/ap/oa?client_id=YOUR_ADS_CLIENT_ID&scope=advertising%3A%3Acampaign_management&response_type=code&redirect_uri=YOUR_URL_ENCODED_REDIRECT_URI&state=YOUR_RANDOM_STATE
   ```
2. 登录并同意，Amazon 跳回注册的 Redirect URI。后端检查 OAuth 错误并核对 `state`，取出 `code`。授权码应尽快在服务端兑换一次。
3. 向 `https://api.amazon.com/auth/o2/token` 发 `application/x-www-form-urlencoded` 的 POST，提交以下字段。表单中的 `redirect_uri` 使用原始回调地址，由 HTTP 库做表单编码。

   | 字段 | 值 |
   | --- | --- |
   | `grant_type` | `authorization_code` |
   | `code` | 回调给出的授权码 |
   | `redirect_uri` | 发起 OAuth 时登记的完整回调地址 |
   | `client_id` | Ads LWA Client ID |
   | `client_secret` | Ads LWA Client Secret |
4. 安全保存响应中的 `refresh_token`，对应 `ADS_REFRESH_TOKEN`。Client ID / Secret 分别对应 `ADS_CLIENT_ID`、`ADS_CLIENT_SECRET`。后续每次任务以 `grant_type=refresh_token` 和该应用的三项凭证换短期 Access Token，字段格式与 2.3 相同。授权码、临时 Access Token 与报表下载链接仅在需要的运行过程中使用。 [Ads 授权码与 Token 官方示例](https://advertising.amazon.com/API/docs/en-us/guides/account-management/authorization/authorization-grants)

### 3.3 查询广告 Profile ID，再验证业务数据

1. 用 Ads Access Token 请求 `GET https://advertising-api.amazon.com/v2/profiles`，带 `Authorization: Bearer <ADS_ACCESS_TOKEN>` 和 `Amazon-Advertising-API-ClientId: <ADS_CLIENT_ID>`。这一步是发现 Profile，后续针对单个广告账户的请求才填该 Profile 的 Scope。
2. 在结果中检查 `countryCode`、`currencyCode`、`timezone` 和 `accountInfo`。美国站应选与目标广告账户匹配且国家为 US 的 Profile；同区可能有多个账户。同名时去广告控制台核对账户标识。将 `profileId` 原样按字符串保存为 `ADS_PROFILE_ID`，避免大整数经表格或 JavaScript 浮点转换被改写。
3. 针对该 Profile 请求广告报表时，再加 `Amazon-Advertising-API-Scope: <ADS_PROFILE_ID>`。报表程序提交 `POST /reporting/reports`，用返回的 `reportId` 轮询 `GET /reporting/reports/{reportId}`。完成后用响应里的临时下载地址拉取并解压 `GZIP_JSON`。下载地址使用独立请求，避免把 Amazon OAuth 头发给下载主机。
4. 商品归档使用 Sponsored Products 的 `spAdvertisedProduct` 日报，按 `advertisedAsin` 筛选所需商品。活动汇总和商品日报使用各自的字段、分组和归因口径。用广告后台相同日期、时区、账户及 7 天归因字段交叉核对。 [Ads 请求头说明](https://advertising.amazon.com/API/docs/en-us/guides/sponsored-display/overview) · [Ads API 文档入口](https://advertising.amazon.com/about-api)

### 3.4 区域与域名

| 示例 `AMAZON_REGION` | SP-API 主机 | Ads API 主机 |
| --- | --- | --- |
| `NA` | `sellingpartnerapi-na.amazon.com` | `advertising-api.amazon.com` |
| `EU` | `sellingpartnerapi-eu.amazon.com` | `advertising-api-eu.amazon.com` |
| `FE` | `sellingpartnerapi-fe.amazon.com` | `advertising-api-fe.amazon.com` |

示例用一个 `AMAZON_REGION` 同时选择两套主机。若销售和广告目标站点的区域不同，可分别配置 SP 和 Ads 的端点。调度时区和数据归属日也要分别设定。 [SP-API 区域端点](https://developer-docs.amazon.com/sp-api/docs/sp-api-endpoints) · [Ads 区域端点](https://advertising.amazon.com/resources/whats-new/register-and-manage-ads-worldwide-with-global-seat)

## 4. 部署到 GitHub

这里的部署是把 Python 代码放在私有仓库，由 GitHub Actions 按计划或人工启动 GitHub 托管 runner。OAuth 回调如需在线接收请求，应部署在 HTTPS 后端。GitHub Pages 适合静态页面，Actions 适合每次启动并结束的批处理。 [GitHub Actions 工作流语法](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)

### 4.1 准备私有仓库和运行入口

在 GitHub 新建一个 Private 仓库，或在你管理的私有仓库中加入工作流。下文使用 `main` 作为默认分支示例。准备两个可单独执行的 API 报表入口，可以放在同一个 Python 脚本中，例如 `python3 amazon_report.py sp` 和 `python3 amazon_report.py ads`。脚本按第 2、3 节读取环境变量、换 Token、查询接口，并将报表分别保存到 `reports/sp.json` 和 `reports/ads.json`。

在根目录保存报表脚本、所需的依赖清单和 `.gitignore`。排除本地 `.env`、`/.venv/`、`__pycache__/` 和临时报表目录 `/reports/`。将第 4.3 节的工作流保存为 `.github/workflows/amazon-report.yml`，按实际脚本名称、参数和输出路径调整。网页上传时也要确认 `.github/workflows/` 已进入提交。

```bash
git add -- amazon_report.py .github/workflows/amazon-report.yml .gitignore
git diff --cached --check
git diff --cached --stat
git commit -m "Set up Amazon API reporting"
git push origin HEAD
```

### 4.2 配置 Secrets 与 Variables

在仓库 **Settings → Secrets and variables → Actions**，分别打开 **Secrets** 和 **Variables**，用 **New repository secret** 或 **New repository variable** 逐个创建。值填原字符串，避免多余的引号、空格或换行。

| 类型 | 名称 | 示例值或来源 |
| --- | --- | --- |
| Secret | `SP_CLIENT_ID` | SP-API 应用 LWA Client ID |
| Secret | `SP_CLIENT_SECRET` | 同一 SP-API 应用的 Client Secret |
| Secret | `SP_REFRESH_TOKEN` | 同一应用针对目标卖家授权生成的 Refresh Token |
| Secret | `ADS_CLIENT_ID` | 获批的 Ads LWA Client ID |
| Secret | `ADS_CLIENT_SECRET` | 同一 Ads LWA 应用的 Client Secret |
| Secret | `ADS_REFRESH_TOKEN` | Ads OAuth 回调兑换的 Refresh Token |
| Variable | `AMAZON_REGION` | 美国站示例填 `NA` |
| Variable | `MARKETPLACE_TIMEZONE` | 美国站示例填 `America/Los_Angeles`，与实际广告档案时区核对 |
| Variable | `ADS_PROFILE_ID` | 按第 3.3 节选中的 Profile ID |
| Variable | `SP_MARKETPLACE_ID` | 美国站示例填 `ATVPDKIKX0DER` |

若已安装 GitHub CLI 且有仓库配置权限，可用以下方式设置。每个 Secret 让 CLI 交互提示输入，避免写进命令历史。将仓库名替换成目标仓库后再执行。

```bash
repo='YOUR_OWNER/YOUR_REPO'
gh auth status
gh secret set SP_CLIENT_ID --repo "$repo"
gh secret set SP_CLIENT_SECRET --repo "$repo"
gh secret set SP_REFRESH_TOKEN --repo "$repo"
gh secret set ADS_CLIENT_ID --repo "$repo"
gh secret set ADS_CLIENT_SECRET --repo "$repo"
gh secret set ADS_REFRESH_TOKEN --repo "$repo"
gh variable set AMAZON_REGION --body NA --repo "$repo"
gh variable set MARKETPLACE_TIMEZONE --body America/Los_Angeles --repo "$repo"
gh variable set SP_MARKETPLACE_ID --body ATVPDKIKX0DER --repo "$repo"
read -r -p 'Ads Profile ID: ' ads_profile_id
gh variable set ADS_PROFILE_ID --body "$ads_profile_id" --repo "$repo"
```

只在可信工作流的执行步骤中通过 `${{ secrets.名称 }}` 注入凭据，通过 `${{ vars.名称 }}` 注入普通配置。把六项凭证放在仓库文件之外，并避免写入日志、Artifacts 或归档。 [GitHub Actions Secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets) · [配置变量](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/store-information-in-variables)

### 4.3 设置 GitHub Actions 并手动验收

下面的工作流示例会在 UTC 时间每天 02:20 拉取报表，也可手动运行。两个任务分别获得所需的凭证。示例假定报表脚本已实现 `--days` 参数和第 4.1 节的输出路径。如脚本有第三方依赖，在执行 Python 前加入依赖安装步骤。

```yaml
name: Amazon API reports
on:
  workflow_dispatch:
  schedule:
    - cron: '20 2 * * *'

permissions:
  contents: read
env:
  AMAZON_REGION: ${{ vars.AMAZON_REGION }}
  MARKETPLACE_TIMEZONE: ${{ vars.MARKETPLACE_TIMEZONE }}

jobs:
  sp:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Fetch sales metrics
        env:
          SP_CLIENT_ID: ${{ secrets.SP_CLIENT_ID }}
          SP_CLIENT_SECRET: ${{ secrets.SP_CLIENT_SECRET }}
          SP_REFRESH_TOKEN: ${{ secrets.SP_REFRESH_TOKEN }}
          SP_MARKETPLACE_ID: ${{ vars.SP_MARKETPLACE_ID }}
        run: python3 amazon_report.py sp --days 7
      - uses: actions/upload-artifact@v4
        with:
          name: amazon-sp-report
          path: reports/sp.json
          if-no-files-found: error
          retention-days: 14

  ads:
    runs-on: ubuntu-latest
    timeout-minutes: 55
    steps:
      - uses: actions/checkout@v4
      - name: Fetch Sponsored Products report
        env:
          ADS_CLIENT_ID: ${{ secrets.ADS_CLIENT_ID }}
          ADS_CLIENT_SECRET: ${{ secrets.ADS_CLIENT_SECRET }}
          ADS_REFRESH_TOKEN: ${{ secrets.ADS_REFRESH_TOKEN }}
          ADS_PROFILE_ID: ${{ vars.ADS_PROFILE_ID }}
        run: python3 amazon_report.py ads --days 7
      - uses: actions/upload-artifact@v4
        with:
          name: amazon-ads-report
          path: reports/ads.json
          if-no-files-found: error
          retention-days: 14
```

1. 将工作流合并到默认分支。打开 **Actions → Amazon API reports → Run workflow**，选择默认分支手动运行一次。
2. 等两个任务结束，在运行详情底部的 **Artifacts** 下载 `amazon-sp-report` 和 `amazon-ads-report`。核对账号、站点、日期、时区和币种，并与对应后台同口径比对。示例的 Artifact 保留期为 14 天。
3. 调整 `schedule` 到所需时间，并在 **Settings → Actions → General** 检查 Actions 已启用。计划触发可能延迟。报表日期应在程序中按目标站点或广告 Profile 的时区计算。

```bash
repo='YOUR_OWNER/YOUR_REPO'
gh workflow run amazon-report.yml --ref main --repo "$repo"
gh run list --workflow amazon-report.yml --limit 5 --repo "$repo"
read -r -p 'Run ID: ' run_id
gh run watch "$run_id" --exit-status --repo "$repo"
gh run download "$run_id" --dir downloaded-reports --repo "$repo"
```

[事件与调度](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule) · [下载 Artifacts](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts)

### 4.4 先在本机跑一次再部署

部署前可先用第 4.1 节准备的脚本验证接口和账户。以下命令在 Bash 中执行，分别输入对应 API 的三项凭证。输入的值由子进程继承，命令结束后随子 Shell 清理。

```bash
(
  set -e
  export AMAZON_REGION=NA MARKETPLACE_TIMEZONE=America/Los_Angeles
  export SP_MARKETPLACE_ID=ATVPDKIKX0DER
  read -rsp 'SP Client ID: ' SP_CLIENT_ID; printf '\n'
  read -rsp 'SP Client Secret: ' SP_CLIENT_SECRET; printf '\n'
  read -rsp 'SP Refresh Token: ' SP_REFRESH_TOKEN; printf '\n'
  export SP_CLIENT_ID SP_CLIENT_SECRET SP_REFRESH_TOKEN
  python3 amazon_report.py sp --days 2
)
(
  set -e
  export AMAZON_REGION=NA MARKETPLACE_TIMEZONE=America/Los_Angeles
  read -r -p 'Ads Profile ID: ' ADS_PROFILE_ID
  read -rsp 'Ads Client ID: ' ADS_CLIENT_ID; printf '\n'
  read -rsp 'Ads Client Secret: ' ADS_CLIENT_SECRET; printf '\n'
  read -rsp 'Ads Refresh Token: ' ADS_REFRESH_TOKEN; printf '\n'
  export ADS_PROFILE_ID ADS_CLIENT_ID ADS_CLIENT_SECRET ADS_REFRESH_TOKEN
  python3 amazon_report.py ads --days 2
)
```

脚本输出到 `reports/sp.json` 和 `reports/ads.json`。首次执行前关闭 Shell 执行跟踪（`set +x`）。如果本机验证通过但 Actions 失败，逐项检查 GitHub 中的名称、值和工作流注入位置。

## 5. 商品日报归档与数据核对

如需留存商品广告日报，可按所需 ASIN 过滤报表，在每次采集时写出 CSV 与元数据。元数据记录采集时间、报表起止日、站点、时区、币种、报表类型和归因口径。目录可用 `data/<商品标识>/reports/daily/<采集日期>/`，目录日期取采集日，业务日期取报表字段。

按完整广告日生成滚动报表可捕捉近期归因回补。多个采集日的快照可能覆盖同一广告日，汇总时按业务键取最新可用快照，避免重复计数。空 CSV 表示此次没有返回符合筛选条件的记录。核对实际投放时，结合报表区间与源报表查看。

需要由工作流提交档案时，为负责提交的任务配置 `contents: write`，使用 `GITHUB_TOKEN`，只暂存明确允许写入的归档路径。用并发组减少多个归档任务同时写入，按仓库分支规则处理推送或 PR。也可按所需访问权限和保留周期使用 Artifact 或独立存储。 [仓库 Actions 权限](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository)

## 6. 故障排查与凭证轮换

| 现象 | 检查顺序 |
| --- | --- |
| 登录同意后回调失败 | 检查 Redirect URI 是否登记且字符一致、`state` 是否和当前会话绑定、授权是否被用户取消。重新开始一次 OAuth，获取新授权码。 |
| LWA 返回 `invalid_client` | 核对 Client ID 与 Client Secret 来自同一应用，检查轮换、复制错误和多余换行。 |
| LWA 返回 `invalid_grant` | 首次换码时检查授权码是否过期、被使用或对应不同的 Redirect URI。刷新时检查 Refresh Token 是否被撤销或与客户端不匹配，必要时重新授权。 |
| 业务接口返回 401/403 | 先确认 Access Token 当前有效、请求头正确、端点区域正确。SP 再检查操作角色、卖家和 Marketplace。Ads 再检查客户端 API 审批、广告用户权限和 Scope 中的 Profile。 |
| Profile 列表为空或找不到美国站账户 | 切换到正确区域的 `/v2/profiles`，确认授权时登录的账号有目标广告账户权限。 |
| 报表长时间等待 / 超时 | 记录 report ID 和状态。检查程序设定的轮询上限和工作流超时时间。先按同一 report ID 查询，再决定是否重提交，避免重复排队。 |
| HTTP 429 或短暂 5xx | 按服务响应的退避提示重试，无法取得提示时使用带随机抖动的指数退避。对报表提交等 POST 先判定是否已接受，回查已有报告后再重试。 |
| Actions 找不到 Run workflow | 确认 workflow 文件已在默认分支、有 `workflow_dispatch`，仓库和组织启用 Actions，当前用户有手动运行权限。 |
| 归档脚本完成但没有新文件 | 查 push 步骤、分支规则、`contents: write` 和实际归档目录。同时核对是否有需要写入的新数据。 |
| 下载不到 Artifact | 选成功的运行，确认上传步骤执行、登录身份能访问私有仓库、产物仍在保留期内。 |
| 数字、归因日期与后台不同 | 先对齐账户、站点、币种、时区、完整日期、过滤范围，再核对归因字段和报表采集时间。 |

轮换时在对应 Amazon 应用生成或更新凭证，更新相同 API 的 GitHub Secrets，手动验收真实读取，再按 Amazon 提供的机制撤销旧凭证。若凭证已经暴露，先撤销或轮换，再处理 Git 历史、日志和产物里的副本。SP 自授权生成新 Refresh Token 时，旧 Token 可能仍可使用，撤销状态需单独核对。涉及 SP-API 受限数据时，按所用操作和 Amazon 数据保护要求选择存储位置及保留策略。 [SP 私有应用授权与凭证行为](https://developer-docs.amazon.com/sp-api/docs/self-authorization) · [GitHub Actions 安全使用指南](https://docs.github.com/en/actions/reference/security/secure-use)

## 7. 交付验收清单

- [ ] SP Private 应用已对目标卖家授权，主报表的店铺销售任务能读取目标站点。
- [ ] Ads 客户端获批，用户同意已完成，`/v2/profiles` 已确认目标广告档案。
- [ ] 六个 Secrets 和四个 Variables 已配置，代码、提交记录和报表中无凭证。
- [ ] 两个主报表任务分别成功，Artifacts 可下载，日期、账户和数据口径已核对。
- [ ] 如已启用商品归档，指定商品目录已生成对应的 CSV 和元数据。
- [ ] 核对 GitHub 默认分支、计划时间、报表数据时区，以及负责重新授权和轮换的人员。
