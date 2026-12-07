# 头颈放疗靶区 Skill 完整索引

> 上海九院放疗中心 · 朱国培 | GitHub: antica1 | v2.7.2 | 2026-10-31
> 18 个公开 Skill · Claude Code & Hermes 双平台（shared-knowledge 已移至私有仓库，2026-08-11）

---

## 一、目录树

```
head-neck-rt-skills/
├── README.md                        # 双平台安装指南
├── CITATION.cff                     # 引用元数据
├── index.html                       # Web 入口页
├── SKILLS_INDEX.md                  # 本文件——完整索引
└── skills/
    │
    ├── neoadjuvant-deescalation/    # 化免新辅助降级（341 行）——被 11 个 Skill 引用
    │
    ├── oral-oropharynx-postop-rt-targets/  # ❌ 已删除（2026-08-14）——拆分为下方两个独立模块
    ├── port-oral-postop/                   # 口腔 PORT 自包含模块（921 行）——含口底铁律
    ├── port-oropharynx-postop/             # 口咽 PORT 自包含模块（252 行）
    │
    ├── oropharynx-definitive-rt/    # 口咽根治性 RT（336 行）
    │
    ├── larynx-rt-targets/          # 喉癌全流程（根治+PORT，415 行）——声门/声门上/声门下/跨声门、Stoma、VI区
    ├── hypopharynx-rt-targets/     # 下咽癌全流程（根治+PORT，406 行）——梨状窝/环后/咽后壁、RP上界C1、VI触发
    │   （2026-08-16 重构：原 laryngeal-hypopharyngeal-rt-targets + larynx-hypopharynx-postop + larynx-hypopharynx-definitive 三合一 → 精简为 2 个按部位模块）
    │
    ├── adenoid-cystic-carcinoma-rt-targets/    # ACC 腺样囊性癌（544 行）
    ├── hncup-rt-targets/            # 原发不明转移癌（543 行）
    ├── npc-rt-target-delineation/   # NPC 鼻咽癌（551 行）
    ├── orbital-tumor-rt-targets/    # 眼眶肿瘤-实体瘤（1011 行；淋巴瘤见 head-neck-lymphoma-rt-targets §九）
    ├── sinonasal-rt-targets/        # 鼻腔鼻窦癌（592 行）
    ├── salivary-gland-rt-targets/   # 唾液腺癌（838 行）
    ├── reirradiation-plan-recommend/     # 再程放疗（537 行）
    ├── head-neck-lymphoma-rt-targets/  # 头颈部淋巴瘤放疗（953 行）🆕
    ├── head-neck-sarcoma-rt-targets/   # 头颈肉瘤全流程（683 行）🆕——软组织肉瘤+骨肉瘤（颌骨）、HYPORT术前大分割、NCT03539172艾坦、SBRT转移灶
    ├── head-neck-rt-methodology/       # 总纲（v1.0.2）🆕——分期四态/侧性三层/不易切净区/SBRT补量 SER，8 个模块 skill 的 related_skills 上游
    ├── merkel-cell-carcinoma-rt-targets/ # 皮肤默克尔细胞癌 MCC（v1.0.0）🆕——SLNB 分水岭三分、原发灶+引流区、NCCN v2.2026 剂量
│
└── head-neck-dvh-plan-review/        # DVH 计划审核（323 行）
```

---

## 二、依赖关系图

```
    │
    ├── neoadjuvant-deescalation ──────────────────────────────────┐
    │   (当患者有新辅助史时加载)                                      │
    │                                                                │
    ├── oral-oropharynx-postop-rt-targets ──────────────────────────┤
    │   (❌ 已删除——拆分如下)                                          │
    ├── port-oral-postop               ← neoadjuvant-deescalation ──┤
    ├── port-oropharynx-postop         ← neoadjuvant-deescalation ──┤
    │                                                                │
    ├── oropharynx-definitive-rt        ← neoadjuvant-deescalation ─┤
    │                                                                │
    ├── larynx-rt-targets            ← neoadjuvant-deescalation ──┤
    ├── hypopharynx-rt-targets       ← neoadjuvant-deescalation ──┤
    │                                                                │
    ├── adenoid-cystic-carcinoma-rt-targets                                     │
    ├── hncup-rt-targets                ← npc-rt-target-delineation  │
    ├── npc-rt-target-delineation                                    │
    ├── orbital-tumor-rt-targets        ← adenoid-cystic-carcinoma-rt-targets   │
    ├── sinonasal-rt-targets                                         │
    ├── salivary-gland-rt-targets       ← adenoid-cystic-carcinoma-rt-targets   │
    ├── reirradiation-plan-recommend                                      │
    └── head-neck-dvh-plan-review                                         │
```

---

## 三、YAML Name ↔ 仓库名对照表

| 仓库名（目录） | YAML `name` | 行数 | 版本 |
|:---|---:|---:|:---:|
| neoadjuvant-deescalation | neoadjuvant-deescalation | 341 | 2.0.5 |
| ~~oral-oropharynx-postop-rt-targets~~ | ~~已删除~~ | — | — |
| port-oral-postop | port-oral-postop | 923 | 1.6.5 |
| port-oropharynx-postop | port-oropharynx-postop | 252 | 1.0.4 |
| oropharynx-definitive-rt | oropharynx-definitive-rt | 336 | 1.1.2 |
| larynx-rt-targets | larynx-rt-targets | 443 | 1.0.2 |
| hypopharynx-rt-targets | hypopharynx-rt-targets | 449 | 1.1.1 |
| adenoid-cystic-carcinoma-rt-targets | adenoid-cystic-carcinoma-rt-targets | 544 | 1.9.3 |
| hncup-rt-targets | hncup-rt-targets | 543 | 1.1.1 |
| npc-rt-target-delineation | npc-rt-target-delineation | 551 | 1.3.2 |
| orbital-tumor-rt-targets | orbital-tumor-rt-targets | 1012 | 1.1.2 |
| sinonasal-rt-targets | sinonasal-rt-targets | 592 | 1.5.3 |
| salivary-gland-rt-targets | salivary-gland-rt-targets | 838 | 1.4.2 |
| head-neck-lymphoma-rt-targets | head-neck-lymphoma-rt-targets | 953 | 1.2.1 |
| head-neck-sarcoma-rt-targets | head-neck-sarcoma-rt-targets | 683 | 1.1.1 |
| reirradiation-plan-recommend | reirradiation-plan-recommend | 537 | 1.8.0 |
| head-neck-dvh-plan-review | head-neck-dvh-plan-review | 323 | 1.3.6 |

> **注意**：2026-08 已完成目录名统一——全部 Skill 的主仓库目录名与 YAML `name` 一致（`hncup-rt-targets`、`adenoid-cystic-carcinoma-rt-targets`、`head-neck-dvh-plan-review`、`reirradiation-plan-recommend`）。旧目录名（`HNCUP-rt-targets`、`head-neck-acc-rt-targets`、`head-neck-dvh-review`、`head-neck-reirradiation`）与旧 YAML name（`cervical-cup-rt-targets`）均已废弃；GitHub 独立仓库若仍用旧名，靠 301 重定向兼容。

---

## 四、跨 Skill 自动联动

| 触发场景 | 自动加载链 |
|----------|-----------|
| "眼眶 ACC" / "泪腺 ACC" | orbital-tumor-rt-targets → adenoid-cystic-carcinoma-rt-targets |
| "腮腺 ACC" / "颌下腺 ACC" | salivary-gland-rt-targets → adenoid-cystic-carcinoma-rt-targets |
| "鼻咽部 ACC" | npc-rt-target-delineation → adenoid-cystic-carcinoma-rt-targets |
| "口腔癌术后 + 化免 pCR" | port-oral-postop → neoadjuvant-deescalation |
| "口咽癌术后 + 化免 MPR" | port-oropharynx-postop → neoadjuvant-deescalation |
| "下咽癌术后 + 化免 pCR" | hypopharynx-rt-targets → neoadjuvant-deescalation |
| "喉癌根治 + 化免 pCR" | larynx-rt-targets → neoadjuvant-deescalation |
| "口咽根治 SIB + 化免 pCR" | oropharynx-definitive-rt → neoadjuvant-deescalation |
| "CUP 颈部转移 + 怀疑 NPC" | hncup-rt-targets → npc-rt-target-delineation |
| "再程放疗 + 需 DVH 审核" | reirradiation-plan-recommend → head-neck-dvh-plan-review |
| "任何靶区生成 + 需 DVH 审核" | any-skill → head-neck-dvh-plan-review |

---

## 五、铁律清单覆盖

| Skill | 铁律条数 | 状态 |
|------|:---:|:---:|
| neoadjuvant-deescalation | ✅ 8 条 | 化免降级梯度规则 |
| port-oral-postop | ✅ 17 条 | 口腔 PORT 铁律（含下颌骨侵犯 pT4a 决策、下颌管径路） |
| port-oropharynx-postop | ✅ 8 条 | 口咽 PORT 铁律 |
| oropharynx-definitive-rt | ✅ 8 条 | 口咽根治铁律 |
| larynx-rt-targets | ✅ 12 条 | 喉全流程铁律（根治+PORT） |
| hypopharynx-rt-targets | ✅ 10 条 | 下咽全流程铁律（根治+PORT） |
| npc-rt-target-delineation | ✅ 11 条 | NPC 铁律 |
| orbital-tumor-rt-targets | ✅ 12 条 | 眼眶铁律 |
| head-neck-dvh-plan-review | ✅ 8 条 | DVH 审核铁律 |
| head-neck-sarcoma-rt-targets | ✅ 12 条 | 头颈肉瘤铁律（软组织+骨） |
| adenoid-cystic-carcinoma-rt-targets | ✅ 19 条 | ACC 三级神经径路铁律（2026-09-13 补）+ 泪腺 ACC 独立口径（2026-11-29 补，PMID 43041427） |
| hncup-rt-targets | ✅ 13 条 | HNCUP 诊断门槛/选择性黏膜/逆流铁律（2026-09-13 补） |
| sinonasal-rt-targets | ✅ 15 条 | 鼻腔鼻窦铁律（2026-09-13 补） |
| salivary-gland-rt-targets | ✅ 15 条 | 唾液腺铁律（2026-09-13 补） |
| reirradiation-plan-recommend | ✅ 14 条 | 再程放疗铁律（2026-09-13 补） |
| head-neck-lymphoma-rt-targets | ✅ 12 条 | 淋巴瘤 ISRT/剂量铁律（2026-09-13 补） |
| head-neck-rt-methodology | ✅ 方法论 4 章 | 总纲（无编号铁律表，以决策框架承载；2026-10-14 收编） |
| merkel-cell-carcinoma-rt-targets | ✅ 10 条 | MCC SLNB 分水岭/引流区铁律（2026-10-14 收编） |

**铁律清单覆盖**：**17/18 已有编号铁律表**（head-neck-rt-methodology 为总纲，以决策框架替代编号铁律）（条数为 2026-09-13 实测：8–17 条/skill，含 2026-09-13 新补的 ACC / hncup / 鼻腔鼻窦 / 唾液腺 / 再程 / 淋巴瘤 6 个）。

---

## 六、双平台兼容性

| 平台 | 机制 | 状态 |
|------|------|:---:|
| Claude Code | 语义匹配 → 自动选择相关 Skill | 16/16 ✅ |
| Hermes Agent | `triggers_on` 触发词匹配 | 16/16 ✅ |
| 前端物质完整性 | `name` `description` `version` `author` `license` | 16/16 ✅ |
| `metadata.hermes` 完整性 | `tags` `triggers_on` `related_skills` | 16/16 ✅ |
| 代码块闭合 | Markdown ``` 配对 | 16/16 ✅ |
| **三件套完整性** | `triggers_on` + 铁律清单 + 靶区规划摘要模板 | **16/16 ✅**（2026-09-13 实测补齐） |

---

## 七、安装命令

**Hermes（一行全装）：**
```
hermes skills install adenoid-cystic-carcinoma-rt-targets
hermes skills install head-neck-dvh-plan-review
hermes skills install head-neck-lymphoma-rt-targets
hermes skills install head-neck-sarcoma-rt-targets
hermes skills install hncup-rt-targets
hermes skills install hypopharynx-rt-targets
hermes skills install larynx-rt-targets
hermes skills install neoadjuvant-deescalation
hermes skills install npc-rt-target-delineation
hermes skills install orbital-tumor-rt-targets
hermes skills install oropharynx-definitive-rt
hermes skills install port-oral-postop
hermes skills install port-oropharynx-postop
hermes skills install reirradiation-plan-recommend
hermes skills install salivary-gland-rt-targets
hermes skills install sinonasal-rt-targets
```

**Claude Code（一行克隆）：**
```bash
git clone https://github.com/antica1/head-neck-rt-skills.git
```

---

---

## 八、仓库与分支对照表（默认分支统一 master；版本列为 2026-10-18 实测）

> **全部 17 个公开仓库 + 私有 `shared-knowledge` 的默认分支统一为 `master`**——2026-09-13 把原 5 个 main 仓库（淋巴瘤 / 化免降级 / 口咽根治 / 口腔 PORT / 口咽 PORT）改名完成。克隆、raw 链接、脚本一律用 `master`；`git ls-remote --heads origin` 探测分支名仅作兜底（2026-10 前建的仓库默认 master，之后新建仓库 GitHub 默认给 main，新建后记得立即改名）。

> **计数口径（2026-10-18）**：`head-neck-rt-methodology`（v1.0.2）与 `merkel-cell-carcinoma-rt-targets`（v1.0.0）于 2026-10-14 收编入聚合主仓库，**目前未单独建独立仓库**——公开仓库计数仍为 17（16 个独立仓库 + 1 个聚合仓库）；若日后补齐这两个独立仓库，计数改为 19。

| 仓库 | 类型 | 默认分支 | 版本（2026-10-18 GitHub API 实测） |
|------|------|:--:|:--:|
| `head-neck-rt-skills` | 聚合主仓库（分发入口，含 SKILLS_INDEX） | master | 本文件 v2.7.2 |
| `adenoid-cystic-carcinoma-rt-targets` | 独立仓库 | master | v1.8.1 |
| `head-neck-dvh-plan-review` | 独立仓库 | master | v1.3.3 |
| `head-neck-lymphoma-rt-targets` | 独立仓库 | master | v1.2.1 |
| `head-neck-sarcoma-rt-targets` | 独立仓库 | master | v1.1.1 |
| `hncup-rt-targets` | 独立仓库 | master | v1.1.1 |
| `hypopharynx-rt-targets` | 独立仓库 | master | v1.0.1 |
| `larynx-rt-targets` | 独立仓库 | master | v1.0.1 |
| `neoadjuvant-deescalation` | 独立仓库 | master | v2.0.3 |
| `npc-rt-target-delineation` | 独立仓库 | master | v1.3.0 |
| `orbital-tumor-rt-targets` | 独立仓库 | master | v1.1.1 |
| `oropharynx-definitive-rt` | 独立仓库 | master | v1.1.1 |
| `port-oral-postop` | 独立仓库 | master | v1.6.2 |
| `port-oropharynx-postop` | 独立仓库 | master | v1.0.2 |
| `reirradiation-plan-recommend` | 独立仓库 | master | v1.8.0 |
| `head-neck-rt-methodology` | 独立仓库 | — | 尚未建仓（聚合仓 v1.0.2） |
| `merkel-cell-carcinoma-rt-targets` | 独立仓库 | — | 尚未建仓（聚合仓 v1.0.0） |
| `salivary-gland-rt-targets` | 独立仓库 | master | v1.3.0 |
| `sinonasal-rt-targets` | 独立仓库 | master | v1.5.1 |
| `shared-knowledge`（私有） | 知识库 + 4 个内部工具技能 | master | v1.13.0 |
| Gitee 镜像 `head-neck-rt-skills` / `shared-knowledge` | 国内备份 | master | 与 GitHub 同步 |

> 独立仓库与聚合主仓库**内容一一对应**：主仓库 `skills/<name>/SKILL.md` 增删改 → 对应独立仓库同步同样内容（推送前先 `git ls-remote --heads origin` 确认分支，再覆盖推送）。

> 朱国培 · 上海交通大学医学院附属第九人民医院口腔颌面-头颈肿瘤科放疗中心
> 授权：CC BY-NC-SA 4.0 | GitHub: antica1
