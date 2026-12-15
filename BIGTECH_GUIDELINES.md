# 大厂公开研发规范调研

> 整理时间：2026-12。Star 数通过 GitHub API 获取，会随时间变化。
>
> 结论先行：阿里、腾讯、字节的**完整内部协作规范基本不公开**；公开的多是**编码规范、安全规范、产品文档中的分支/评审模板，以及技术博客里的工程实践总结**。若想找最完整的公开对标，可参考 Google、Microsoft、GitLab。

## 一、横向对比

| 公司 | 公开了什么 | 公开程度 | 代表链接 |
| --- | --- | --- | --- |
| 阿里巴巴 | Java 开发手册（含 PMD 实现与 IDE 插件）、前端规约、云效 DevOps 文档（MR 模板、代码评审、AI 评审等） | 编码规范较完整；协作流程以产品文档形式部分公开 | [alibaba/p3c](https://github.com/alibaba/p3c)、[alibaba/f2e-spec](https://github.com/alibaba/f2e-spec) |
| 腾讯 | 代码安全指南、AlloyTeam 代码规范、TDesign Starter 开发规范（含分支规范）、腾讯云 CODING 等产品文档 | 编码与安全规范公开较多；内部研发流程未完整公开 | [Tencent/secguide](https://github.com/Tencent/secguide)、[AlloyTeam/CodeGuide](https://github.com/AlloyTeam/CodeGuide) |
| 字节跳动 | 无完整规范仓库；以技术团队文章、开源官网与开源合规政策为主 | 仅有碎片化的工程实践分享 | [字节跳动开源官网](https://opensource.bytedance.com/) |
| Google | Engineering Practices（以 Code Review 指南最著名） | 代码审查方法论完整公开 | [google/eng-practices](https://github.com/google/eng-practices) |
| Microsoft | Code-with Engineering Playbook | 工程协作与交付实践较完整 | [microsoft/code-with-engineering-playbook](https://github.com/microsoft/code-with-engineering-playbook) |
| GitLab | 公司 Handbook（含工程、协作、流程手册） | 公开程度业界最高 | [handbook.gitlab.com](https://handbook.gitlab.com/) |

## 二、阿里巴巴

### 公开内容

- **[alibaba/p3c](https://github.com/alibaba/p3c)（30.8k★）**：《阿里巴巴 Java 开发手册》的 PMD 规则实现与 IDE 插件，覆盖命名、常量、集合、并发、异常、日志、MySQL、工程结构等规约。
- **[alibaba/f2e-spec](https://github.com/alibaba/f2e-spec)（1.1k★）**：阿里巴巴前端规约及配套工具，在线版 <https://alibaba.github.io/f2e-spec/>。
- **云效 DevOps 文档**：公开了合并请求模板、代码评审、分支保护、AI 辅助评审等产品能力，可视为其内部研发流程的产品化沉淀：
  - [合并请求模板](https://help.aliyun.com/en/yunxiao/user-guide/review-description-and-consolidation-template)
  - [AI 辅助代码评审](https://help.aliyun.com/en/yunxiao/user-guide/ai-intelligent-code-review)

### 未公开

- 内部 AONE 平台上的需求 → 分支 → 评审 → 发布的完整流程
- 内部代码评审审批制度、发布准入与变更管理细则

## 三、腾讯

### 公开内容

- **[Tencent/secguide](https://github.com/Tencent/secguide)（13.4k★）**：腾讯代码安全指南，覆盖 C/C++、JavaScript、Node、Go、Java、Python 等语言的安全编码规范，属于 DevSecOps 安全左移实践的公开成果（[官方介绍](https://security.tencent.com/index.php/blog/msg/189)）。
- **[AlloyTeam/CodeGuide](https://github.com/AlloyTeam/CodeGuide)（1.3k★）**：[在线版](https://alloyteam.github.io/CodeGuide/) AlloyTeam 前端代码规范。
- **TDesign Starter 开发规范**：公开了分支规范（`develop` 主干、`feature` 功能分支、`hotfix` 修复分支、合并前 rebase、MR 合入等），见 [开发规范](https://tdesign.tencent.com/starter/docs/react/develop-rules)。
- 腾讯云 CODING / 工蜂等 DevOps 产品文档中的分支管理、代码审查内容。

> 注意：网络上流传的所谓“腾讯内部编码规范 PDF”多为非官方流出资料，版本与适用范围无法确认，不建议作为正式依据。腾讯内部 TEG 等 BG 的研发流程也主要见于员工博客分享。

## 四、字节跳动

### 公开内容

- **没有公开发布完整的内部协作规范仓库**。
- 工程师在技术社区分享的实践文章，信息量较大：
  - [《Monorepo 下 Git 工作流的最佳实践》](https://xie.infoq.cn/article/f3364c8c2b4fcdfc90edb6c20)：对比小型 Monorepo 的 Feature branch 与中大型 Monorepo 的 Trunk-based 工作流及选型标准。
  - [《字节研发设施下的 Git 工作流》](https://juejin.cn/post/6875874533228838925)：提到内部 CR 覆盖率、GitHub Flow 为主的分支模式及改进思路。
  - [《字节三年，谈谈一线团队如何搞工程化》](https://developer.cloud.tencent.com/article/2416328)：编码规范工具化卡点、数据大盘、非编码规范的运营策略。
- 开源与合规侧：字节跳动开源官网与开源合规政策（OSPO），偏开源治理而非内部研发流程。

## 五、真正完整公开的对标

- **Google Engineering Practices**：[google/eng-practices](https://github.com/google/eng-practices)（23.3k★）——Code Review 指南（作者指南 + 审查者指南）写得最系统，直接可借鉴。
- **Microsoft Code-with Engineering Playbook**：[microsoft/code-with-engineering-playbook](https://github.com/microsoft/code-with-engineering-playbook)（2.8k★）——从需求、设计、开发、测试到发布的工程实践手册。
- **GitLab Handbook**：<https://handbook.gitlab.com/>——把公司协作、工程流程、度量方式几乎全部公开，是研究研发组织规范的最佳样本。
- **GitHub Flow**：<https://githubflow.github.io/>——小团队轻量分支协作模型。
- **GitHub Docs**：<https://docs.github.com>——分支保护、PR 审查、Rulesets、Actions、安全功能的权威说明。

## 六、给小/中型团队的借鉴组合

不必照搬某一家大厂，推荐按以下顺序组合使用：

1. **编码规范**：Java 用阿里 p3c；前端用阿里 f2e-spec 或 AlloyTeam CodeGuide；安全编码用腾讯 secguide。
2. **分支与评审**：GitHub Flow / Trunk-based（见字节文章与 GitLab Handbook）；PR 评审细则参考 Google eng-practices。
3. **流程与门禁**：参考 Microsoft Playbook 与 [PRACTICAL_MEDIUM.md](./PRACTICAL_MEDIUM.md) 中的组织级 Rulesets、CODEOWNERS、必需检查、Environments 审批。
4. **安全底线**：凭据管理、Secret scanning、依赖审查、代码扫描，参考 [PRACTICAL_MEDIUM.md](./PRACTICAL_MEDIUM.md) 安全清单。
5. **度量与迭代**：用 DORA 指标 + PR 响应/存活时长，定期复盘并删减低价值流程。

> 大厂的规范往往是**规模与组织架构的产物**，小团队只需吸收其中通用的原则：主干可发布、小步提交、自动化门禁、评审留痕、权限最小化。

## 七、数据来源

- GitHub Star 数：GitHub API（截至 2026-12）
- 腾讯代码安全指南官方介绍：<https://security.tencent.com/index.php/blog/msg/189>
- 阿里云效文档、TDesign 文档（链接见上）
- 字节跳动技术团队文章（链接见上）
- Google / Microsoft / GitLab 公开仓库与官网
