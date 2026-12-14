# HiCuz Global Survival Skill & Open-Source Emergency Guides（HiCuz 全球异乡应急攻略）

> **Not everyone has someone to call when life hits hard.**
> 一个面向全球华语及多族裔旅居者、留学生、海外务工者与独行旅客的**开源离线应急攻略与 AI Skill 知识库**。
> 配套 iOS App：**HiCuz SOS · 应急联系人与锁屏急救卡**（纯离线双语急救锁屏卡 + vCard 离线应急二维码 + 带 GPS 坐标的求援短信/邮件 + AI Skill 提示词生成器；NFC 应急手环硬件直达为后续规划）。

---

## 三种用法，一个仓库

| 你是谁 | 你在哪 | 怎么用 |
|---|---|---|
| **当事人** | 正在现场 | 打开 [`SKILL.md`](./SKILL.md) 喂给任意 AI，说清「我在哪 + 发生什么」，拿五段式保命方案 |
| **家属 / 朋友** | 收到 HiCuz SOS 求援邮件 | 把邮件里的 **GPS 坐标 + 可读地址 + 时间戳** 一起发给 AI，按「家属 72 小时模式」一步步打过去 |
| **出行者 / 贡献者** | 出发前 | 让 AI 为任意陌生城市（莫斯科、斐济、纽约下东区……）按 [`TEMPLATE.md`](./TEMPLATE.md) 生成并核验一份本地攻略 |

**30 秒上手**：把 [`SKILL.md`](./SKILL.md) 全文复制给 ChatGPT / Claude / Gemini / DeepSeek / 本地模型，然后补一句：

```text
我是[身份]，现在在[城市 / 地址 / GPS 坐标]，遇到[问题]，我[语言不通 / 没有当地朋友 / 证件丢了]。
请按 Skill 的对应模式输出。
```

家属收到求援邮件时，把整封邮件贴进去即可——坐标和地址都在里面，不需要自己翻译。

## 先做一件小事：锁屏三秒自查

不用安装，也不用留个人信息。这一步只用 iPhone 系统功能：

1. 问清谁愿意接电话，一起核对国际区号、号码和方便接听的时段。
2. 打开「健康」，点右上角头像，进入「医疗急救卡」，核对联系人，自己决定要不要「锁定时显示」。
3. 锁屏后在密码界面点「紧急情况」，看能不能找到。只核对，不拨号。

[打开自查页](https://apps.hequbing.com/zh/apps/hicuz-sos/#check) · [订阅每月城市指南](https://apps.hequbing.com/zh/apps/hicuz-sos/#updates)（最多每月 1 封，随时退订）

## 为什么开源这个仓库？

- 独立开发者维护不了全球 200 个国家的实时黄页，但开源社区可以一起沉淀**经过核验的当地保命知识**（包括斐济、老挝、非洲小城等冷门目的地）。
- 任何人都可以把 [`SKILL.md`](./SKILL.md) 直接喂给自己的 AI，瞬间获得冷静、结构化、**不胡编号码**的「本地应急顾问」。
- 仓库中的高频硬核内容会精选打包进 **HiCuz SOS** App 的离线技能库，断网也能用。

## 设计原则：奥卡姆剃刀，不穷举

我们**刻意不做**「全球每个小警局 / 验尸官办公室电话大全」——那类号码过期快、维护不动，写错了比不写更危险。

我们沉淀的是**不会过期的四类东西**：

1. **国家级 / 州级权威入口**（急救短号、领保电话、司法与警察官网）；
2. **号码与辖区规律**（联邦制国家的验尸官归州或县；外岛救援依赖海运与军方；短号漫游常打不通，要备国际格式）；
3. **判断规则**（GPS / 地址 → 国家 → 州/省 → 县/市 → 对应机构）；
4. **核验方法**（认官网域名、看页面更新日期、两个来源交叉比对）。

具体到某个小城市的号码，交给 **AI 现场生成 + 官方入口复核**，并在文中标注「需核实」。`places/` 只收录**高频目的地**或**有独特坑点**的地方。

## 目录结构

- [`SKILL.md`](./SKILL.md)：可直接复制/导入任意 AI 的全球异乡应急 Skill（支持城市名、地址、GPS 坐标；含现场 / 家属 / 出行前三种模式）。
- [`TEMPLATE.md`](./TEMPLATE.md)：`places/` 攻略的统一八节模板。
- [`CONTRIBUTING.md`](./CONTRIBUTING.md)：投稿规则、核验标准与审核清单。
- [`LICENSE.md`](./LICENSE.md)：社区非竞品许可（可自由使用，禁止用于竞品应急联系 / 锁屏安全 App）。
- [`places/`](./places/)：按国家/城市整理的社区核验攻略（每条附官方来源与核验日期）：
  - [`places/usa-nyc.md`](./places/usa-nyc.md) — 美国纽约（地铁求助、911 中文口译、医院免费口译与失联 SOP）
  - [`places/fiji.md`](./places/fiji.md) — 斐济（楠迪/苏瓦急救号、使领馆与孤岛旅行注意事项）
  - [`places/laos-vientiane.md`](./places/laos-vientiane.md) — 老挝万象（报警/急救/公益救援车 1623 与防坑提醒）
  - [`places/australia-melbourne.md`](./places/australia-melbourne.md) — 澳大利亚墨尔本与维州（重大事件报警、领保、医院与遗体交接、境外家属求助及费用跟进）
  - [`places/canada-toronto.md`](./places/canada-toronto.md) — 加拿大多伦多（911 中文口译、非紧急报警、失踪报案与领保入口）
  - [`places/singapore.md`](./places/singapore.md) — 新加坡（999/995、警察非紧急热线、医院查询与领保入口）
  - [`places/philippines-manila.md`](./places/philippines-manila.md) — 菲律宾马尼拉（911、失联/被困处理顺序与领保入口）
  - [`places/malaysia-kualalumpur.md`](./places/malaysia-kualalumpur.md) — 马来西亚吉隆坡（999、医院查询、失踪报案与领保入口）
  - [`places/canada-vancouver.md`](./places/canada-vancouver.md) — 加拿大温哥华（911 中文口译、失踪报案与领保入口）
  - [`places/australia-sydney.md`](./places/australia-sydney.md) — 澳大利亚悉尼（000、非紧急警察协助 131 444、口译与领保入口）
  - [`places/newzealand-auckland.md`](./places/newzealand-auckland.md) — 新西兰奥克兰（111、非紧急警察 105、失踪报案与领保入口）
  - [`places/thailand-bangkok.md`](./places/thailand-bangkok.md) — 泰国曼谷（191/1669/199、医院查询、失踪报案与领保入口）
  - [`places/cambodia-phnompenh.md`](./places/cambodia-phnompenh.md) — 柬埔寨金边（117/118/119、失联/被困处理顺序与领保入口）
  - [`places/cambodia-sihanoukville.md`](./places/cambodia-sihanoukville.md) — 柬埔寨西哈努克港（117/118/119、西港处理顺序与领保入口）
  - [`places/myanmar-yangon.md`](./places/myanmar-yangon.md) — 缅甸仰光（199/191/192、安全前提下的求助顺序与领保入口）
  - [`places/myanmar-mandalay.md`](./places/myanmar-mandalay.md) — 缅甸曼德勒（199/191/192、曼德勒处理顺序与领保入口）
  - [`places/pakistan-karachi.md`](./places/pakistan-karachi.md) — 巴基斯坦卡拉奇（15/16/1122、安全前提下的求助顺序与领保入口）
  - [`places/pakistan-islamabad.md`](./places/pakistan-islamabad.md) — 巴基斯坦伊斯兰堡（15/16/1122、首都处理顺序与领保入口）
  - [`places/pakistan-lahore.md`](./places/pakistan-lahore.md) — 巴基斯坦拉合尔（15/16/1122、拉合尔处理顺序与领保入口）
  - [`places/venezuela-caracas.md`](./places/venezuela-caracas.md) — 委内瑞拉加拉加斯（911、安全前提下的求助顺序与领保入口）
  - [`places/nigeria-lagos.md`](./places/nigeria-lagos.md) — 尼日利亚拉各斯（112、安全前提下的求助顺序与领保入口）
  - [`places/nigeria-abuja.md`](./places/nigeria-abuja.md) — 尼日利亚阿布贾（112、首都处理顺序与领保入口）
  - [`places/kenya-nairobi.md`](./places/kenya-nairobi.md) — 肯尼亚内罗毕（999、安全前提下的求助顺序与领保入口）
  - [`places/russia-moscow.md`](./places/russia-moscow.md) — 俄罗斯莫斯科（112/102/103、求助顺序与领保入口）
  - [`places/russia-vladivostok.md`](./places/russia-vladivostok.md) — 俄罗斯海参崴（112/102/103、远东处理顺序与领保入口）
  - [`places/uganda-kampala.md`](./places/uganda-kampala.md) — 乌干达坎帕拉（999/112、安全前提下的求助顺序与领保入口）
  - [`places/kyrgyzstan-bishkek.md`](./places/kyrgyzstan-bishkek.md) — 吉尔吉斯斯坦比什凯克（112/102/103、求助顺序与领保入口）
  - [`places/drc-kinshasa.md`](./places/drc-kinshasa.md) — 刚果（金）金沙萨（112、安全前提下的求助顺序与领保入口）

## 怎么投稿（没有 GitHub 账号也可以）

### 方式一：GitHub PR / Issue

懂 Git 的话最省事：新增 `places/<country>-<city>.md`，按 [`TEMPLATE.md`](./TEMPLATE.md) 写，然后在下面的目录里加一行。规则见 [`CONTRIBUTING.md`](./CONTRIBUTING.md)。

### 方式二：发邮件到 `hefangsheng@gmail.com`

**很多海外华人没有 GitHub 账号，这完全没问题。** 直接把内容发邮件过来，我们整理后替你提交，并保留你希望的署名（真名、昵称，或匿名）。

**邮件主题格式**（照抄，方便分类）：

```text
[HiCuz Guide] 城市名 / 国家 应急攻略投稿
[HiCuz Guide] 更正：城市名 + 具体哪一条
[HiCuz Guide] 新增坑点：城市名 + 一句话
```

例如：

```text
[HiCuz Guide] 莫斯科 / 俄罗斯 应急攻略投稿
[HiCuz Guide] 更正：纽约 911 中文口译流程已变化
[HiCuz Guide] 新增坑点：斐济外岛撤离看潮汐船班
```

**邮件正文请按这个模板填**（能填多少填多少，缺的写「不清楚」比猜一个号码好）：

```text
1. 地点：国家 / 州或省 / 城市 / 具体区域
2. 适用人群：留学生 / 务工 / 旅游 / 长期居住
3. 报警与急救：号码 + 是否支持英语或中文 + 你实际拨打的经验
4. 使领馆或官方入口：名称 + 官网链接 + 你是否亲自核验过
5. 当地真实坑点：最值得提醒别人的 1–3 件事
6. 医院 / 翻译 / 法律援助：名称 + 入口 + 是否需要预约
7. 官方来源链接与核验日期（reviewedAt: YYYY-MM-DD）
8. 署名方式：真名 / 昵称 / 匿名
```

**投稿前请务必**：

- **先搜一下有没有重复**（README 目录 + `places/` 文件名 + 仓库搜索）。有就补充或更正，不新建平行条目。
- **不要发当事人的真实姓名、照片、门牌号、病历、护照号**。案例只写公开报道能证实的事实。
- **不要发需要付费才能看的「内部渠道」**，也不要附私人微信、募捐链接或中介广告。

## 与 HiCuz SOS App 的关系

这个仓库和 App 是**互补**的，不是二选一：

- **攻略开源、免费、可被任何 AI 读取**——你甚至不需要装 App 就能用；
- **App 负责「离线 + 一键 + 不占手」**：锁屏急救卡、NFC 手环碰一碰、断网也能亮出紧急联系人与双语求助句；
- **App 发出的 SOS 邮件自带 GPS 坐标与可读地址**，家属把邮件贴给 AI，就回到本仓库的「家属 72 小时模式」。

换句话说：**开源攻略负责「知道该做什么」，App 负责「在最糟的时刻还能做得出来」。**
如果你觉得这份攻略有用，欢迎试用 **HiCuz SOS**（App Store 链接即将补充）——但即使不用 App，这里的全部内容也永久免费开放。

## 许可

本仓库采用 [HiCuz Guide 社区非竞品许可 v1.0](./LICENSE.md)：

- ✅ 个人、公益、教学、研究、AI Agent 使用、翻译、修改、再分发——**免费**，署名 HiCuz 即可；
- ❌ **不得**用于构建、内嵌、分发、推广或训练与 **HiCuz SOS** 竞争的应急联系 / 锁屏安全类 App；
- ⚠️ 内容为社区参考，**不替代当地急救服务**，号码与政策会变化，请以官方渠道为准。

投稿即表示同意按该许可发布。商业或授权问题请联系 **hefangsheng@gmail.com**。

## 免责声明

本仓库由社区志愿者维护，不是急救机构、不是律师事务所、不代表任何政府或使领馆。
**紧急情况请先拨打当地急救电话。** 发现错误欢迎提 PR 或发邮件更正。
