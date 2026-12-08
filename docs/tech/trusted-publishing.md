# 可信发布（Trusted Publishing）：基于 OIDC 的软件包发布与跨平台对比

**Trusted Publishing（可信发布）** 是一种基于 **OIDC（OpenID Connect）** 的软件包发布认证机制：CI 平台在构建与发布时动态签发身份令牌，软件包注册中心验证仓库与工作流身份后，换发短期发布凭证，从而避免在 CI 中长期保存静态 API Token。

本文整理日期：2026-12-08。各包管理平台的 OIDC 支持范围、CLI 最低版本与安全策略持续演进，实际配置前请核对官方文档。相关页面：[开发工具链对比](devtools.md)、[包管理器](package/README.md)。

## 什么是可信发布

严格来说，可信发布验证的不是笼统的“仓库所有权”，而是一组经过明确授权的 CI 身份声明（Claims），通常包含：

- 代码托管平台的组织或用户（Owner，并校验不可变的 `repository_owner_id` 等标识，防止改名冒充）
- 仓库名称（Repository）
- 发布工作流（Workflow）
- 可选的部署环境（Environment）

这种方式将发布权限从“长期持有的静态密钥”转移为“可验证、可约束的 CI 工作流身份”。

## 以 PyPI 为例：工作原理与配置

### 工作原理

```text
GitHub Actions（身份提供方）
  │  1. 证明当前运行来自指定的 Owner / Repository / Workflow / Environment
  │     并签发 OIDC 身份令牌
  ▼
PyPI Trusted Publishers
  │  2. 验证 OIDC 签名及身份声明（Claims）
  │  3. 验证通过，交换短期 PyPI API Token（仅授权对应项目，最长有效期 15 分钟）
  ▼
发布 Python 软件包
     4. 上传 wheel / sdist 产物
```

整个过程基于 OIDC 身份验证与短期令牌交换，不需要向 PyPI 提供 GitHub 密码或仓库访问令牌，也不需要在 GitHub Secrets 中存放长期 `PYPI_API_TOKEN`。

### PyPI 保存的信任关系

假设目标项目为：

- GitHub 仓库：`octo-org/sampleproject`
- 发布工作流：`.github/workflows/release.yml`
- GitHub Environment：`pypi`
- PyPI 包名：`sampleproject`

PyPI 侧记录的信任绑定为：

| 字段 | 配置值 | 说明 |
| --- | --- | --- |
| Owner | `octo-org` | 同时校验不可变的 `repository_owner_id` |
| Repository | `sampleproject` | 目标仓库名 |
| Workflow | `release.yml` | 仅限 `.github/workflows/` 下的指定工作流文件 |
| Environment | `pypi` | 可选，但官方强烈建议启用 |

### 在 PyPI 侧配置

- **已有项目**：登录 [PyPI](https://pypi.org/) → **Your Projects** → 目标项目 **Manage → Publishing** → 添加 GitHub Actions Trusted Publisher，填入 Owner、Repository、Workflow 文件名及 Environment。
- **新项目**：进入 [Publishing 页面](https://pypi.org/manage/account/publishing/) 预先配置 **Pending Publisher**。首次成功发布时会自动转为正式 Publisher；需注意 Pending Publisher 不会提前锁定包名。

### GitHub Actions 示例

```yaml
name: Publish to PyPI

on:
  push:
    tags:
      - "v*"

jobs:
  publish:
    runs-on: ubuntu-latest

    environment: pypi

    permissions:
      id-token: write

    steps:
      - uses: actions/checkout@v4

      - name: Build
        run: |
          pip install build
          python -m build

      - name: Publish
        uses: pypa/gh-action-pypi-publish@release/v1
```

### 传统 Token 与可信发布对比

| 维度 | 传统 API Token | Trusted Publishing |
| --- | --- | --- |
| 凭证形态 | 静态 API Token | 动态 OIDC 身份交换短期凭证 |
| 获取方式 | 人工生成并写入 CI Secrets | CI 运行时自动获取 |
| 有效期 | 长期有效，需手动轮换 | 短期有效（PyPI 最长 15 分钟） |
| 泄漏风险 | Secret 泄漏即可长期滥用 | 无需保存长期密钥 |
| 权限边界 | 依赖密钥管理 | 绑定到仓库、工作流与部署环境 |

### 安全边界与加固建议

一个容易忽略的风险是：**拥有仓库写权限的人，可能通过修改受信任的 `release.yml` 间接获得 PyPI 发布权限**（例如把触发条件改成普通分支或 PR）。PyPI 官方建议将 Trusted Publisher 本身视为 API Token 级别的权限，并采取以下措施：

1. 使用独立的发布工作流，避免与常规 CI 构建混用；
2. 对 `pypi` Environment 配置人工审批（Required reviewers）和部署分支/标签限制；
3. 严格控制仓库写权限；
4. 将 `id-token: write` 权限收敛在发布 Job，不要放在整个 Workflow 顶层；
5. 禁止不可信的 PR 代码进入具备发布权限的工作流。

此外，Trusted Publishing 证明的是**谁有权发布**，并不自动证明代码本身安全，也不等同于产物与特定 Git Commit 的强绑定；后者可结合 PyPI 的 **Attestations（供应链来源证明）** 补充解决。

## 主流包管理平台对比

截至 2026 年 12 月，各主要语言生态的包管理平台对 OIDC 可信发布的支持情况如下：

| 平台 | OIDC 可信发布 | 支持的 CI 来源 | 绑定的主要身份 |
| --- | --- | --- | --- |
| PyPI | 支持 | GitHub Actions 等 | Owner、Repo、Workflow、Environment |
| npm | 支持 | GitHub Actions、GitLab.com、CircleCI Cloud | 组织、Repo、Workflow、Environment |
| crates.io | 支持 | GitHub Actions、GitLab.com | 仓库、工作流等身份 |
| RubyGems | 支持 | GitHub Actions | Owner、Repo、Workflow、Environment |
| NuGet | 支持 | GitHub Actions、GitLab | Owner、Repo、Workflow、Environment |
| Hex.pm | 支持 | GitHub Actions | Repo、Workflow、Environment |
| Maven Central | 尚未支持 | 静态 User Token | 账号及命名空间权限 |

### 各平台特点与差异

- **npm（CI 支持面最广）**：除 GitHub Actions 外，还支持 GitLab.com 与 CircleCI Cloud（需 npm CLI 11.5.1+、Node.js 22.14.0+）。启用 Trusted Publishing 后会自动生成 provenance attestations，无需额外传 `--provenance`；目前不支持 Self-hosted Runner。
- **crates.io（安全策略更严格）**：提供 **Trusted Publishing Only Mode**，开启后可彻底禁用传统 API Token 发布，强制所有新版本走可信发布；同时官方禁止 `pull_request_target` 和 `workflow_run` 事件触发可信发布，缩小工作流攻击面。
- **RubyGems（支持共享工作流）**：允许将发布工作流放在独立的共享仓库中，由单一工作流授权发布多个 Gem，适合大型 Monorepo 或多项目统一发布流水线。
- **NuGet（GitHub / GitLab 双支持）**：通过 OIDC 令牌兑换一次性临时 API Key，有效期 **1 小时**，每个 OIDC Token 仅可兑换一次，适合 .NET 团队替代长期 API Key。
- **Hex.pm（结合人工审批）**：2026 年 11 月推出基于 GitHub Actions OIDC 的 Workload Identity，并配套 **Staged Publishing**——发布后先进入待审批状态，需具备 2FA 的维护者批准后才正式生效。目前限制为不能用 Workload Identity 创建全新公开包或完成首次发布。

### 安全能力对比

| 能力 | PyPI | npm | crates.io | NuGet | RubyGems |
| --- | --- | --- | --- | --- | --- |
| OIDC 身份验证 | 支持 | 支持 | 支持 | 支持 | 支持 |
| 限定具体工作流 | 支持 | 支持 | 支持 | 支持 | 支持 |
| Environment 约束 | 支持 | 支持 | 支持 | 支持 | 支持 |
| 强制禁用传统 Token 发布 | — | — | 支持 | — | — |
| 来源证明（Provenance / Attestations） | 支持 | 自动生成 | 需另行配置 | — | — |
| 短期发布凭证 | 支持 | 支持 | 支持 | 支持 | 支持 |

> 表中 `—` 表示截至整理日期未确认具备该项原生能力，不代表平台缺少其他形式的安全控制。

## 非 OIDC 的同类机制

部分平台不通过 OIDC 向第三方证明身份，而是借助同平台短期令牌或仓库同步实现类似效果：

| 平台 / 机制 | 认证方式 | 是否依赖仓库权限 | 说明 |
| --- | --- | --- | --- |
| GitHub Packages | `GITHUB_TOKEN` | 是 | 本质为 GitHub App Installation Token，权限受仓库与工作流限制；Maven/Gradle 等类型采用 Repository-scoped permissions |
| GitLab Package Registry | `CI_JOB_TOKEN` | 是 | 每次 Job 自动生成并在结束后失效，继承触发者权限，可通过 Allowlist 限制跨项目访问 |
| Packagist | Git 仓库 + Webhook | 是 | Composer 直接从 Git 仓库拉取源码并以 Git Tag 识别版本，无需上传构建产物；但 Webhook 仍可能使用 API Token，并非完全无密钥 |
| Maven Central | User Token | 否 | 依赖账号与命名空间凭据 |

## 演进趋势与设计原则

软件包发布的身份认证正在经历从静态密钥向细粒度上下文授权的演进：

1. **传统账号密码**：直接使用用户名与密码发布；
2. **长期 API Token**：支持自动化与权限细分，但存在长期凭据泄漏与轮换负担；
3. **同平台短期 CI Token**：如 `GITHUB_TOKEN`、`CI_JOB_TOKEN`，由 CI 运行时自动签发；
4. **OIDC Trusted Publishing**：跨平台验证仓库、工作流与环境身份，消除长期发布密钥；
5. **OIDC + Provenance + 人工审批**：同时验证“谁能发”“产物从哪来”以及“发布前是否经维护者确认”。

从安全模型来看，**仓库写权限不应直接等同于软件包发布权限**。更合理的最小授权边界是：

```text
Registry + Repository + Workflow + Ref + Environment
```

即把发布权限授予经过审查的特定工作流与受保护环境，而非授予整个仓库的所有写入者。同时，OpenSSF 也在推动跨生态的 *Trusted Publishers for All*，促使更多包注册中心采用统一的可信发布标准。

## 参考资料

- [PyPI Documentation — Trusted Publishers](https://docs.pypi.org/trusted-publishers/)
- [npm Docs — Trusted publishing for npm packages](https://docs.npmjs.com/trusted-publishers)
- [crates.io — Trusted Publishing](https://crates.io/docs/trusted-publishing)
- [RubyGems Guides — Trusted Publishing](https://guides.rubygems.org/trusted-publishing/)
- [Microsoft Learn — NuGet Trusted Publishing](https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing)
- [Hex.pm — Workload Identity & Staged Publishing](https://hex.pm/blog)
- [OpenSSF — Securing Software Repositories](https://openssf.org/)
