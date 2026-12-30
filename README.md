# 门店工作台

**[浏览网页版作品集 ↗](https://1258998781-arch.github.io/store-workbench-portfolio/)**　·　ZHANG RONGCHUAN　/　2026

<a href="https://1258998781-arch.github.io/store-workbench-portfolio/"><picture><source media="(max-width: 600px)" srcset="assets/project-cover-mobile.png"><img src="assets/project-cover.png" alt="闭店前，把交接发出去。12 月 20 日单次实测：从 ERP 取数到发出交接邮件，共 45 秒。图为电脑端交接页及手机库存树。"></picture></a>

## 开发手记

[![2026 年 10 月 1 日至 12 月 29 日，共 200 个正式版本，分布在 72 个发布日期。](assets/release-calendar.png)](assets/release-calendar.png)

**09.14**　第一封自动交接邮件先发给了我自己。第二天，门店开始用它交班。

**10.15**　租赁订单接上打印模板。柜台不用再抄一遍器材和租期，核对后就能打印。

**11.12**　库存和报表开始同步。接待时用手机查有没有货，回到前台用电脑看整张库存表。

**12.22**　从第一封邮件算起，工作台稳定运行满 **100 天**。

**12.26 → 12.29**　更新了年度参与海报和跨月排班，教室门口的签到屏也能按日预览。

[更多版本记录 ↗](https://1258998781-arch.github.io/store-workbench-portfolio/#releases)

## 使用与开发数据

**10,472** 次 HTTP 请求　·　**47** 个记录日　·　**223** 次/日（记录日均）

请求量前五模块：今日交接 2,812 次、库存管理 2,073 次、系统维护 1,833 次、活动管理 1,225 次、经营分析 1,011 次。

<sub>2026.11.04—12.20（20 日仅至 21:57）；统计已记录页面及部分表单请求，不等同访客或操作数，未覆盖日期不补零。</sub>

| 日常操作 | 原用时 | 现用时 |
| :--- | ---: | ---: |
| 交接表 | 约 30 分钟 | **约 1 分钟** |
| 查库存 | 约 60 秒 | **约 10 秒** |
| 处理现场订单 | 约 3 分钟 | **约 1 分钟** |

<sub>交接表从 ERP 取数至邮件发出，12 月 20 日单次实测 45 秒；除该实测外，其余用时均为操作估算。</sub>

**98,586** 行应用代码　·　**40,160** 行测试代码　·　**244** 次 Git 提交

<sub>代码按 12.28 正式版非空行统计，504 个应用文件及 269 个测试文件，应用不含测试、文档、工具及 vendor；Git 提交以 12.29 正式版本可达历史计数。</sub>

## 工作原理

### 01　库存树与模糊匹配

顾客只报机型和颜色，也能快速查货。

**库存快照 → 名称归一及本地索引 → 树形或按词匹配 → 可用量**

`xt5` 匹配 X-T5，不误匹配 X-T50。规则式模糊检索，非语义搜索；精确货位需完整选择机型、配置、颜色且有权限。

### 02　活动预测

**同类报名曲线 → 按提前期调整权重 → 历史到场比、现场到场估计及降雨修正 → 到场范围**

经验模型 V1.1，辅助备座及备器材。12.02 回看，36 场最后一次事前预测对照人工确认总到场，**MAE 5.64 人**；提前 4–7 天（35 场）7.71 人。MAE 是平均绝对误差，非准确率。

### 03　销售预测

**历史销售 → 近四周指数加权 → 贝叶斯日历 / 短期回归候选 → 独立回测**

11.23—12.20 四个完整周，基线 WAPE 54.2%，候选 65.0%，保留基线。

**7 天销售额 WAPE：25.11% → 21.67%（离线实验）**。2026.07.01—11.23 共 146 个逐日预测起点（窗口重叠），原日历模型与仅用历史销售序列的 TimesFM 3.0（Mac 离线实验）对照；未确认门店启用。WAPE 为总绝对误差除以实际销售额绝对值之和，非准确率。

### 04　交接报表自动化

**库存与销售并行导出 → 核对 → 按营业日合并 → Excel 与邮件**

保留原有模板和手工记录。12.20 ERP 取数至邮件发出单次实测 **45 秒**。

**[模型对照、回测与工作流程 ↗](https://1258998781-arch.github.io/store-workbench-portfolio/#principles)**

## 界面选页

### 年度参与海报

保留首次上课和首次租赁，再从不同类别、不同月份挑选片段；店员可以换选，生成封面和年度足迹。

[![年度参与海报界面，左侧预览两张海报，右侧勾选活动与租赁记录。](assets/poster-desktop.webp)](assets/poster-desktop.webp)

### 排班月历

整月一起看，哪天早班、晚班有几个人，一眼就能找到。[看个人班表 →](assets/roster-personal.png)

[![月排班表，逐日列出早晚班在岗人数。](assets/roster-month.png)](assets/roster-month.png)

### 今日交接

[![今日交接页，经营数据、待办、当日租赁交接与班次。](assets/handover.png)](assets/handover.png)

### 库存查询与扫码盘点

[![桌面库存看板，按机型套装、颜色和镜头列出库存。](assets/inventory-desktop.png)](assets/inventory-desktop.png)

<p align="center">
<a href="assets/inventory-mobile.png"><img src="assets/inventory-mobile.png" width="236" alt="手机库存树：逐级选择机型、套机与颜色"></a>
<a href="assets/stocktake-scan.png"><img src="assets/stocktake-scan.png" width="236" alt="连续扫码盘点：一维码模拟输入与已盘点状态"></a>
</p>

### 活动报名预测

[![活动看板，报名进度、预估报名及到场人数。](assets/activities.png)](assets/activities.png)

### 租赁单打印

选中订单后按校准坐标套印预印表单，序列号有歧义时交由店员确认。

[![租赁订单自动填入器材、租期等信息后预览打印。](assets/rental-print.png)](assets/rental-print.png)

[更多桌面和手机界面 ↗](https://1258998781-arch.github.io/store-workbench-portfolio/#gallery)　·　[实际使用记录 ↗](https://1258998781-arch.github.io/store-workbench-portfolio/#usage)

<sub>截图取自工作台，经营金额、人物、班次和订单均为演示数据。扫码图使用模拟输入。版本数统计原工作台的正式发布，不是本展示仓库的提交数。</sub>
