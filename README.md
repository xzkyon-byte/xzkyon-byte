![Kyon — 独立开发者 · 广告技术与短剧基础设施](https://raw.githubusercontent.com/xzkyon-byte/xzkyon-byte/main/assets/banner.svg)

# Kyon · `xzkyon-byte`

我是一名独立开发者，专注把**广告投放、内容采集与分发**做成可自托管、可审计、能长期维护的工程系统。偏好 Python 与 TypeScript，重视清晰的模块边界、默认安全的运行方式，以及可复现的交付流程。

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Next.js 16](https://img.shields.io/badge/Next.js%2016-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Self-hosted](https://img.shields.io/badge/self--hosted-0F766E?style=flat-square) ![MIT](https://img.shields.io/badge/license-MIT-0F766E?style=flat-square)

---

## 01 · 项目一览

| 项目 | 定位 | 关键能力 | 技术栈 |
| --- | --- | --- | --- |
| [OVERDRIVE](https://github.com/xzkyon-byte/overdrive) | 超频投放中枢 | 8 渠道统一投放管理 / 多租户 / 默认 dry-run | Python · 自托管 |
| [EPISODE 404](https://github.com/xzkyon-byte/episode-404) | 短剧采集与归档 | 3 渠道 / 目录索引 / 并发下载 / ffmpeg 转封装 | Python 标准库 · ffmpeg |
| [LIN.CRAZY DORAMA](https://github.com/xzkyon-byte/lin-crazy-dorama) | 独立短剧网站 | Next.js 前台 / 最小运营后台 / 版本化发布契约 | Next.js 16 · TypeScript |

三个仓库均以 MIT 协议开源，只保留干净代码与可复现配置，不包含运行数据、账号凭据与内部部署信息。

## 02 · 项目速览

[![OVERDRIVE：超频投放中枢](https://raw.githubusercontent.com/xzkyon-byte/xzkyon-byte/main/assets/card-overdrive.svg)](https://github.com/xzkyon-byte/overdrive) [![EPISODE 404：自托管短剧采集与归档平台](https://raw.githubusercontent.com/xzkyon-byte/xzkyon-byte/main/assets/card-episode404.svg)](https://github.com/xzkyon-byte/episode-404)

[![LIN.CRAZY DORAMA：独立短剧网站](https://raw.githubusercontent.com/xzkyon-byte/xzkyon-byte/main/assets/card-lin-crazy.svg)](https://github.com/xzkyon-byte/lin-crazy-dorama) ![工程取向：自托管优先、默认安全、可复现交付](https://raw.githubusercontent.com/xzkyon-byte/xzkyon-byte/main/assets/card-principles.svg)

## 03 · 工程取向

- **自托管优先**：数据与部署留在自己手里，尽量减少对第三方托管服务的依赖。
- **默认安全**：写操作默认 dry-run，凭据与运行数据不进版本库，鉴权与配置边界明确。
- **少依赖、易迁移**：采集与归档侧基于 Python 标准库 + ffmpeg；前端采用 Next.js + TypeScript。
- **可复现交付**：清晰的 README、多语言文档、版本化发布契约与 CI 校验，让项目能被直接跑起来。

## 04 · 在线实例

| 服务 | 说明 | 源码 |
| --- | --- | --- |
| [ads.shiodoki.cn](https://ads.shiodoki.cn) | OVERDRIVE 自托管运行实例 | [overdrive](https://github.com/xzkyon-byte/overdrive) |

## 05 · 协作与联系

- **问题反馈 / 功能建议**：欢迎到对应仓库提交 Issue —— [OVERDRIVE Issues](https://github.com/xzkyon-byte/overdrive/issues) · [EPISODE 404 Issues](https://github.com/xzkyon-byte/episode-404/issues) · [LIN.CRAZY DORAMA Issues](https://github.com/xzkyon-byte/lin-crazy-dorama/issues)
- **合作与技术交流**：可通过 GitHub 主页或仓库 Issue 发起联系。

---

*Build · Ship · Self-host*
