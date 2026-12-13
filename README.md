# 炎症小体组装与 Gasdermin D 介导的细胞焦亡孔道（诺贝尔生理学或医学奖轨道候选）

- **日期 Date**：2026-12-13 08:10（Asia/Shanghai）
- **学科 Field**：Physiology or Medicine / 生理学或医学（先天免疫、炎症小体、炎性 caspase-1/4/5/11、Gasdermin D 孔道、细胞焦亡 pyroptosis）
- **状态 Status**：Open — formal statement, NOT proved（开放命题占位，未完成证明）
- **许可 License**：Apache-2.0

> 诚实边界：本仓库「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。本课题为免疫与细胞死亡研究档案，不提供单一可证明数学定理，Lean 脚手架仅为仓库一致性保留，云端不编译、不验证。

## 一、研究背景

白细胞介素-1β（IL-1β）是驱动发热、急性炎症与自身炎症性疾病的关键促炎细胞因子，但它以无活性前体 pro-IL-1β 合成，必须经炎性蛋白酶 caspase-1 切割才能成熟释放。长期以来，caspase-1 如何在胞质中被组装、激活一直不清楚。先天免疫系统通过胞质模式识别受体感知病原相关分子模式（PAMP）与内源危险信号（DAMP），但把「信号识别—caspase-1 激活—IL-1β 成熟—细胞死亡」串成一个分子平台的概念，直到 2002 年才被提出。

2002 年，瑞士洛桑大学的 Jürg Tschopp 团队在 *Molecular Cell* 上描述了一个可诱导的高分子量蛋白复合物，其中包含 NALP1（现名 NLRP1）、接头蛋白 ASC（PYCARD）、caspase-1 与 caspase-5，并将其命名为 **inflammasome（炎症小体）**，首次提出它是激活炎性 caspase、加工 pro-IL-1β 的分子平台。此后 NLRP3、NLRC4、AIM2 等多个传感器型炎症小体被陆续发现。

但炎症小体激活后如何导致细胞裂解性死亡（后来被称为 pyroptosis，焦亡），又悬置了十多年。直到 2015 年，两个独立团队分别用正向遗传筛选与 CRISPR-Cas9 全基因组筛选，同时鉴定出孤儿蛋白 **Gasdermin D（GSDMD）** 为炎性 caspase 的直接底物：caspase-1/4/5/11 切割 GSDMD 后，其 N 端结构域解除分子内自抑制，插到细胞膜上寡聚成孔，执行焦亡并为 IL-1β 释放提供通道。这一发现把焦亡重新定义为由 gasdermin 家族打孔蛋白介导的程序性坏死。

## 二、核心议题（免疫/细胞死亡档案框架，非可证明定理）

本课题追踪两条相互衔接的主线：其一，炎症小体作为「传感器—接头 ASC—pro-caspase-1」组装平台如何经同源结构域（PYD/CARD）相互作用寡聚、激活 caspase-1 并成熟 IL-1β/IL-18；其二，炎性 caspase 切割 GSDMD 后 N 端 gasdermin 结构域如何在膜上组装成孔、执行焦亡并介导 IL-1β 释放。这一议题属于先天免疫与调控性细胞死亡范畴，不提供可证明的数学定理。

## 三、里程碑论文与证据（据官方与公开来源）

- **2002 命名炎症小体**：Martinon F., Burns K., Tschopp J.，*Molecular Cell* 10(2):417–426，《The inflammasome: a molecular platform triggering activation of inflammatory caspases and processing of proIL-beta》。在无细胞体系与 THP-1 细胞中证明 NALP1/ASC/caspase-1 复合物为 caspase-1 激活与 pro-IL-1β 成熟所必需，首次提出「inflammasome」概念，并将其与周期性发热综合征（NLRP3 突变）联系起来。
- **2004 生理验证与 NLRP3**：Tschopp 团队报告与自身炎症突变相关的 NLRP3 也可形成含 ASC、cardinal 与 caspase-1 的炎症小体；Dixit 团队构建 Asc 与 Nlrc4（Ipaf）敲除小鼠，证明缺失后 IL-1β/IL-18 成熟与 caspase-1 依赖性细胞死亡受损，确立炎症小体在感染与危险信号应答中的生理地位。
- **2015 GSDMD 独立双发现（邵峰组）**：Shi J., Zhao Y., Wang K., …, Shao F.，*Nature* 526:660–665（DOI 10.1038/nature15514，2015-09-16 在线）。用 CRISPR-Cas9 全基因组筛选 caspase-11 与 caspase-1 依赖性焦亡，鉴定 GSDMD 为必需底物；caspase-1 与 caspase-4/5/11 特异性切割 GSDMD 连接 N/C 结构域的 linker，释放具内在焦亡活性的 gasdermin-N 段。
- **2015 GSDMD 独立双发现（Dixit 组）**：Kayagaki N., …, Dixit V.M.，*Nature* 526:666–671（DOI 10.1038/nature15541）。以 ENU 正向遗传筛选在小鼠中定位 Gsdmd 突变，证明 caspase-11 切割 GSDMD 介导非经典炎症小体（胞质 LPS）信号与焦亡。
- **打孔机制**：GSDMD 被切为约 31 kDa 的 N 端段与约 22 kDa 的 C 端段；N 段结合质膜内侧的磷酸化磷脂酰肌醇与心磷脂，从胞质侧插入膜内并寡聚，形成内径约 10–16 nm 的规则孔道（16 聚体），足以让成熟 IL-1β（约 4.5 nm）与 caspase-1（约 7.5 nm）通过。2016 年 Liu 等（Wu/Lieberman）与 Ding 等（邵峰）分别以电镜与高分辨晶体结构解析 gasdermin 孔道/自抑制构象。
- **非经典通路**：人 caspase-4/5（小鼠同源 caspase-11）可直接结合胞质革兰阴性菌 LPS，激活后切割 GSDMD，触发焦亡、NLRP3 活化与内毒素休克。
- **疾病与转化**：NLRP3 突变所致冷卟啉相关周期性综合征（CAPS）、痛风尿酸结晶、家族性地中海热等自身炎症病以过度 IL-1β 生成为特征，临床已用 IL-1 受体拮抗剂（anakinra）与抗 IL-1β 单抗（canakinumab）治疗；GSDMD 孔道是脓毒症、肠炎与肿瘤免疫中焦亡相关干预的新靶点，焦亡亦可诱发高效抗肿瘤免疫反应。

## 四、人物与机构

- **Jürg Tschopp**（1951-07-05 生于瑞士 Liestal，2011-03-22 在瑞士阿尔卑斯徒步时因心脏病突发逝世）：瑞士生化学家，巴塞尔大学 Biozentrum 1979 年生物物理博士，Scripps 研究所随 Müller-Eberhard 做博士后（阐明补体 C9 多聚体成孔、穿孔素 granzyme 机制），1982 年入职洛桑大学生化系，1990 年任正教授，2003 年任系共同主任，2009 年创立洛桑关节炎研究所。其团队 2002 年命名 inflammasome。
- **邵峰（Feng Shao）**（1972 年生于江苏淮安）：北京生命科学研究所（NIBS）研究员、学术副所长，2020 年起清华大学讲席教授；1996 年北京大学应用化学学士、1999 年中科院生物物理所硕士、2003 年密歇根大学生物化学博士、哈佛医学院 Damon Runyon 博士后，2005 年回国建组。中国科学院院士、德国国家科学院 Leopoldina 院士、EMBO 外籍成员、美国微生物学院院士；2015 年与 Dixit 组独立鉴定 GSDMD，确立 gasdermin 家族为膜打孔蛋白、重定义焦亡。
- **Vishva M. Dixit 与 Nobuhiko Kayagaki**（Genentech，旧金山）：以 ENU 正向遗传筛选独立鉴定 GSDMD 为 caspase-11/焦亡底物；Dixit 同时是凋亡 caspase 与坏死性凋亡（RIPK）领域的重要贡献者。

## 五、认可（非诺贝尔奖）

- 邵峰获 2013 年首届 HHMI 国际青年科学家奖、2019 年未来科学大奖生命科学奖、2022 年 William B. Coley 基础与肿瘤免疫学杰出研究奖、蛋白质学会 Irving Sigal 青年科学家奖、求是杰出科学家奖（2019）、何梁何利科学与技术进步奖（2016）、陈嘉庚科学奖生命科学奖（2022），成果入选 *Nature Immunology Reviews* 2021 年免疫领域二十年二十项标志性发现。
- 截至建仓，炎症小体/焦亡核心方向与上述人物**尚未获得诺贝尔生理学或医学奖**；本轮未检索到 Gairdner、拉斯克、突破奖、Clarivate 引文桂冠等顶级背书，选题依据为公开影响力与临床转化重要性，需在局限中如实说明。

## 六、预期贡献

- 为生理医学奖轨道提供一份可追溯的先天免疫档案：2002 Tschopp 命名炎症小体、2015 邵峰/Dixit 双组独立鉴定 GSDMD、gasdermin-N 打孔机制、非经典 caspase-4/5/11–LPS 通路、自身炎症与肿瘤免疫转化齐备，关键论文年份、期刊与合作者可回溯；
- 展示「胞质危险感知平台组装—炎性 caspase 切割—gasdermin 成孔—IL-1β 释放」这一现代先天免疫与调控性坏死范式，与已获奖的 Toll 样受体先天免疫（2011）、凋亡（2002）、自噬（2016）形成清晰区分；
- 为自身炎症病、脓毒症、肠炎与抗肿瘤焦亡免疫的靶点比较研究提供事实基线。

## 七、局限与风险

- 「有望获奖」为公开热度与影响力选题判断，不构成获奖预测；生理医学奖由卡罗琳斯卡医学院评选，核心人物（Tschopp 已于 2011 年逝世）尚未获得该奖，且本轮未检索到 Gairdner/拉斯克/突破奖/引文桂冠等近期顶级背书，评奖存在不确定性；
- 本课题属实验免疫学与细胞死亡生物学，不提供数学形式化命题，`candidateStatement` 为占位 `True`、`sorry` 未完成证明，云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build`；
- 炎症小体激活的上游调控、GSDMD 孔道的精细组装与细胞膜修复（ESCRT-III）拮抗、焦亡在不同组织中的双刃剑效应仍在研究中，GSDMD 选择性抑制剂的成药性与安全性尚未成熟；
- 与已获奖方向划界：2026 光遗传学（Deisseroth/Hegemann/Nagel）、2025 外周免疫耐受/Treg（Brunkow/Ramsdell/Sakaguchi）、2024 microRNA（Ambros/Ruvkun）、2023 mRNA、2018 免疫检查点、2011 Toll 样受体先天免疫（Beutler/Hoffmann/Steinman）、2002 凋亡、2016 自噬均已获奖；本课题与已覆盖的 cGAS-STING（胞质 DNA→I 型干扰素）、Th17/IL-17、anti-TNF、JAK-STAT 通路相互补充而不重复。

## 八、References（关键资料，可追溯）

1. Martinon F., Burns K., Tschopp J. 2002 *Molecular Cell* 10(2):417–426（命名 inflammasome，NLRP1/ASC/caspase-1 平台）：纪念综述见 Nature Cell Death Differ.（in memory of Jurg Tschopp）：http://www.nature.com/articles/cdd2011159.pdf
2. Shi J., Zhao Y., Wang K., …, Shao F. 2015 *Nature* 526:660–665，DOI 10.1038/nature15514（CRISPR 筛选鉴定 GSDMD 为焦亡执行蛋白）：https://www.nature.com/articles/nature15514
3. Kayagaki N., …, Dixit V.M. 2015 *Nature* 526:666–671，DOI 10.1038/nature15541（ENU 筛选，caspase-11 切割 GSDMD 的非经典炎症小体信号）：https://www.nature.com/articles/nature15541
4. 北京生命科学研究所邵峰实验室 2015-09-16 新闻《解析细胞炎性坏死（细胞焦亡）的关键分子机制》：http://www.nibs.ac.cn/newsshow.php?cid=4&id=1521
5. 中科院生物物理所王大成课题组与北生所合作 GSDMA3 高分辨结构与 16 聚体孔道（2016）：http://www.ibp.cas.cn/jz/2016kyjz/202411/t20241104_7421493.html
6. 陈嘉庚科学奖基金会：邵峰 2022 生命科学奖（LPS 胞内受体与 GSDMD 发现、gasdermin 膜打孔）：https://tsaf.cas.cn/ljhjqk/cjgkxj/asj/2022/202212/t20221201_4955062.html
7. *Science* 2011 Jürg Tschopp (1951–2011) 讣告：https://www.science.org/doi/full/10.1126/science.1207046
8. 诺贝尔基金会 2025 生理学或医学奖公报（外周免疫耐受/Treg，避让对照）：https://www.nobelprize.org/prizes/medicine/2025/press-release/

## 九、仓库结构

```
doubao-nobel-inflammasome-gasdermin-pyroptosis-skill/
├── README.md          # 中文摘要（本文件）
├── README.en.md      # 英文摘要（章节逐条对齐）
├── Topic.lean        # Lean 4 开放命题占位 stub（namespace NobelDaily；sorry 未完成）
├── lakefile.toml     # lake 配置，defaultTargets 与 lean_lib 名 NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md      # 0.1.0 初始条目（中英双语）
```

## 十、许可

本仓库以 Apache-2.0 许可发布。事实档案仅供研究参考，不构成政策主张或对任何机构的背书。
