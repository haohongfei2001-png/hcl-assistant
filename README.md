# HCL Assistant

**Assistant-first：一个能够持续交流、允许更正、在新信息出现后修订理解并帮助用户完成任务的AI助手。** 这是产品目标，不是当前已验证能力。长期终局：`Understand → Revise → Judge → Help → Act`；**Judge仅是长期目标，未实现为通用能力、未验证、未生产启用。**

## Canonical product entry

唯一产品事实源是 `haohongfei2001-png/hcl-assistant/main`。正式采用的唯一产品方案为 [Product Master Plan 1.2 / A2-Product](HCL_ASSISTANT_PRODUCT_MASTER_PLAN.md)；[UX Spec](docs/UX_SPEC.md) 与 [Visual System](docs/VISUAL_SYSTEM.md) 是同一方案的具体规范，不是替代方案。

开发先读 [STATUS](STATUS.md)、[DEVELOPMENT_PLAN](DEVELOPMENT_PLAN.md)、[AGENTS](AGENTS.md)、[Document Authority](docs/DOCUMENT_AUTHORITY.md)。数据/运行契约见 [contracts](contracts/PRODUCT_CONTRACTS_V1.md)。当前队列如下：

<!-- CURRENT_PRODUCT_QUEUE_START -->
**NEXT_READY: M3-01_CONSUMER_MEMBERSHIP_AND_PAYMENTS**

当前产品阶段：ASSISTANT_FIRST_REFINEMENT_IMPLEMENTING。唯一当前任务：M3-01。

普通用户会员订单、核验、主动续费与到期基础已合入；真实商户适配、价格条款与完整商业验收未完成，默认关闭。验收：M13、M14、M15、M16、M17、M18、M19

任务认领与writer见control/plan.json；exact-head及exact-main验收是采用条件。
<!-- CURRENT_PRODUCT_QUEUE_END -->

验收未完成前不推进下一包。

当前队列机器投影为 `control/plan.json.product_development`。顶层旧phase/next_ready仅是L0–L2.5完成与L3生产门槛记录，不是第二套live队列；自动消费者迁移列入P0-01，未迁移者不得据旧字段新调度产品任务。

## Current implementation and entry

For the latest exact-main engineering and remaining delivery scope, read the
[2026-10-07 delivery checkpoint](docs/DELIVERY_STATUS_20261007.md). Historical
mock/development and setup descriptions below retain their original evidence scope;
they are not a fresh inventory of live account or provider settings.

L0–L2 mock产品与L2.5受限development bridge已合入main；基线PR #5与并发合入的维护PR #6见 [adoption record](docs/PRODUCT_REVIEW_ADOPTION.md)。普通Web消息仍MOCK，没有通用模型回答；L2.5只在明确配置的隔离synthetic路径执行固定runtime slice。production remains disabled，efficacy remains NOT_TESTED。P0/P1整改及Continuum V1共享界面已实现，受限验收见[P1-03证据](docs/P1_03_EVIDENCE.md)。

Python >=3.11标准库/SQLite；React/TypeScript/Vite版本由npm lock固定。没有托管provider服务或生产认证；默认mock/Pages/CI保持零provider调用；另行授权的D1开发态DeepSeek链路已完成原始合成输入验证，不改production runtime lock或生产权限。历史证据见 [acceptance](docs/ACCEPTANCE_MATRIX.md) 与 [execution](docs/EXECUTION.md)。

既有 [upstream runtime synchronization](docs/RUNTIME_UPSTREAM_SYNC.md) 的hourly/manual候选验证与lock-only审阅维护继续保留，正常实验执行仍只读reviewed exact lock。它不是第二套产品开发队列；当前writer与新main仍受维护publisher的冲突检查。同步代码、workflow、C12契约和 [sync evidence](docs/RUNTIME_SYNC_EVIDENCE.md) 从已合入PR #6原样继承，不由本次文档工作实现或扩权。

## GitHub Pages synthetic preview

`https://haohongfei2001-png.github.io/hcl-assistant/`

这是browser-only静态脚本演示：无Python/SQLite backend、真实HCL、provider调用、服务器持久化或研究数据。**只使用合成信息，不输入真实私密数据。** P0-01已实现并验证受限的临时、删除、文件读取及显式更正/依据契约，实际验收与限制见 [Pages boundary and limitations](docs/PAGES_PREVIEW.md)。不能从“模拟”字样推定数据控制行为已正确。

## One-command development chat

在配置好的本地电脑中运行 `npm run chat`，同一命令启动API与共享网页、等待就绪并打开浏览器；Ctrl-C同时停止二者。首次普通依赖安装为 `npm ci --ignore-scripts`。需要操作员直接安全输入配置时运行 `npm run chat -- --configure`；密钥和本地访问密码是隐藏终端输入，不进入网页、仓库或浏览器存储。

已验证DeepSeek后端开发链路和固定HCL合成Bridge参与，UI链路另有零调用浏览器测试；没有声称真实provider浏览器端到端或用户Mac安装已经验收。首轮6次开发调用授权已用完并关闭，不能拿旧grant初始化新的额度。后续本地使用需要一个安全配置且明确获准的新产品运行环境/额度，见[操作说明与实际结果](docs/DEVELOPMENT_CHAT.md)。用户已于2026-10-01批准云端托管适配；代码与离线验收见 [cloud hosting](docs/CLOUD_HOSTING.md)。真实托管地址、账户配置及新模型额度尚未启用；下面的Pages仍只是静态演示。

## Run the existing local synthetic product

身份为隔离测试身份，不是生产认证。HTTP固定loopback。仅合成输入；TXT/Markdown/UTF-8，64KiB；注册不证明完整理解。当前local临时会话正文在进程内存，重启丢失；持久会话可恢复，未知中断不自动重调adapter。不要把该后端行为等同于独立Pages实现。

```sh
npm ci --ignore-scripts
mkdir -p .local
python3 -m apps.api.server --database .local/mock.sqlite
# Second shell
npm run dev
```

原始synthetic用法与限制见 [scenarios](docs/SYNTHETIC_SCENARIOS.md)。任意未支持输入保留未解析，不宣称一般中文/语义能力。

## Existing verification

```sh
python3 scripts/fetch_development_runtime.py /tmp/hcl-assistant-development-runtime
export HCL_DEVELOPMENT_ARTIFACT=/tmp/hcl-assistant-development-runtime
python3 scripts/check_planning.py
python3 scripts/check_repository.py
python3 -m unittest discover -s tests -v
npm run build
npx playwright install chromium --only-shell
npm run test:browser
python3 scripts/smoke_development_bridge.py "$HCL_DEVELOPMENT_ARTIFACT"
```

P0-01已迁移root checker/报告/advance消费者到唯一product_development队列，继续独立验证旧11包及L3边界。队列通过不等于界面验收通过。Hosted exact-head/main CI记录实际SHA与结果；通过不等于生产隐私、语义泛化、Judge或效力证明。

L3仍需I06处置、固定获准production artifact/interface、产品adapter scope验证、明确执行/数据授权。受限development接口与版本见 [Experimental Runtime Bridge](docs/EXPERIMENTAL_RUNTIME_BRIDGE.md)。不得为终局目标自动开放provider、研究数据或agent。

## Development-only chat amendment (2026-09-30 23:48 UTC)

Historical authorization/dependency record: D1-01 is now completed within its bounded evidence scope; the initial six-call grant is closed. Current task state is the live queue above.

User-authorized D1-01 takes priority after adopted P1-02 and before P1-03. The provider-free restriction remains binding for historical mock/refinement tests and the existing HCL Bridge lock; it is not a permanent prohibition on this new gated product-owned DeepSeek transport. See [development chat contract](docs/DEVELOPMENT_CHAT.md). No live budget, configured server or public deployment is implied by code authorization. Production, research efficacy and private-data gates remain unchanged.

## Cloud hosting amendment (2026-10-01 08:36 UTC)

Owner approved C1-01 engineering adaptation after P1-03 for isolated Vercel/Postgres hosting. This adds a bounded package to the sole current queue; it does not reopen completed packages, change the reviewed HCL lock, authorize account provisioning, create credentials, reuse another app database, authorize real private data or renew the exhausted provider grant. Offline CI remains zero provider calls. Runtime hosting is not production HCL activation or efficacy evidence. Details: [cloud hosting contract](docs/CLOUD_HOSTING.md).

## Six-point chat refinement amendment (2026-10-01)

Owner approved U1-01 following the screenshot review: compact growing composer, tighter Home, correct cleared-history state, one search and on-demand background/attachment details, three supported contextual actions, and neutral readable surfaces within Continuum V1. This is the sole implementation writer; accepted digital-being assets, provider/Bridge/security and production gates stay unchanged. Verification and bounded scope: [U1-01 evidence](docs/U1_01_EVIDENCE.md).

## Ordinary account amendment (2026-10-01 19:40 UTC)

Owner explicitly requested ordinary-user registration/login development while the optional guest trial remains inactive. M1-01 delivered the bounded account engineering slice: verified account identity, tenant and operational isolation, server-owned entitlement and global-budget checks, and bounded automatic session continuity in the existing UI. This code work does not enable Supabase Auth, create live accounts/credentials, install membership grants, open public database rights, start the guest clock or authorize real private data. See [account contract](docs/MEMBER_ACCOUNTS.md).

## 知识产权声明 | Intellectual Property Notice

**Copyright © 2026 Hongfei Hao. All Rights Reserved.**

本仓库公开用于作品展示、技术交流与学术研究，未采用开源许可证。公开展示不授予额外的使用权。

作者依法保留对其原创源代码、界面设计、视觉资产、交互设计的具体表达、技术文档及其他原创成果的全部相关权利。

除法律另有规定、GitHub 服务条款允许或已有有效授权外，未经作者事先书面许可，任何个人、团队、组织或企业，无论规模大小、是否营利，均不得：

- 复制、修改、移植、分发或重新包装上述受保护的成果。
- 通过人工或人工智能等方式，对上述成果进行实质性复制或复刻。
- 将上述成果全部或部分整合到其他产品、服务或商业项目中。
- 通过更换品牌、修改外观或重构代码等方式掩盖未经授权的复制和使用。

第三方内容的权利归原权利人所有，适用其各自的许可条款。作者欢迎交流与授权合作，并保留依法追究侵权责任的权利。

*我愿意公开自己的创造，也希望每一位创造者都能尊重他人为原创所付出的时间、思考与劳动。*

<details>
<summary>English · Public repository, no open-source license</summary>

This repository is public for demonstration, technical discussion and academic research. Publication grants no additional rights. Hongfei Hao reserves all rights to his original source code, interface designs, visual assets, creative expression of interactive features, technical documentation and other protected works.

Except as permitted by law, the GitHub Terms of Service or an existing valid license, individuals and organizations of any size, whether commercial or nonprofit, need the author’s prior written permission to copy, modify, port, distribute, repackage or substantially reproduce this work, including with AI tools, or to incorporate any part of it into another product, service or commercial project. Rebranding, visual changes or code refactoring do not excuse unauthorized copying or use.

Third-party materials remain subject to their respective licenses. The author welcomes inquiries about licensing and collaboration and reserves the right to pursue legal remedies for infringement.

</details>
