# 通达信极速选股器 (`tdx_fast_scanner`) 

⚡ 秒级选股 · 快如闪电

基于 **Rust + `eframe/egui` + `rayon`** 构建的桌面端极速选股器，专为高频刷股、多公式连跑与盘中快节奏盯盘打造——依托全市场内存驻留缓存、多核并行计算与公式执行计划短路，实现**秒级选股、快如闪电**的响应体验。

<img width="2559" height="1380" alt="image" src="https://github.com/user-attachments/assets/a75535a6-3cb4-4948-bbd7-5982105b52d5" />
<img width="2559" height="1380" alt="image" src="https://github.com/user-attachments/assets/35e1839d-99d0-41fc-880b-950682fae04c" />
<img width="2559" height="1380" alt="image" src="https://github.com/user-attachments/assets/dc8c9791-7595-430f-98a4-2f0fba822d22" />
<img width="2559" height="1380" alt="image" src="https://github.com/user-attachments/assets/f7a64b43-81da-4f7d-a70e-dd30ab51be67" />
<img width="2559" height="1380" alt="image" src="https://github.com/user-attachments/assets/f8354415-3e98-4639-8cd8-b5a653665892" />
<img width="2559" height="1380" alt="image" src="https://github.com/user-attachments/assets/122f1e39-058f-42a5-932c-c85151ea0523" />
<img width="2559" height="1380" alt="image" src="https://github.com/user-attachments/assets/fe8deffc-cfbd-4f0b-bb6c-74c545daa86e" />
<img width="2559" height="1380" alt="image" src="https://github.com/user-attachments/assets/0dcc9a4c-f9c5-4623-af3d-e43b61b65f3e" />

---

## ⚡ 为什么能做到秒级选股

- **全市场内存缓存池 + 磁盘持久化**：建池后将全市场日线/多周期 K 线、除权除息与行业/板块映射驻留内存，切换公式、调整参数或连续复扫无需反复读盘与重新拉取全量底稿，真正实现秒级出结果。
- **多核并行计算**：充分利用多核 CPU 并行拆解全市场标的求值，把原本耗时的批量指标扫描压缩到极短响应窗口。
- **编译期 CBO 代价排序 + 短路跳过重算**：公式引擎按计算与 I/O 代价自动编排逻辑分支，轻量条件先过滤，未命中即跳过筹码分布与专业财务等高开销读取；关闭实时快照或走区间纯内存重算时进一步省去网络与刷新等待。
- **轻量即时界面与多公式共振**：结果表格支持列冻结、多列组合排序与多公式汇总共振，选股命中后可秒切联动通达信客户端跟进。

---

## 核心特性

- **⚡ 秒级全市场与区间选股**：支持多板块组合、多周期（日/周/月/分钟线）、单日快照与历史区间回测选股，连续调参和切换公式顺滑跟手。
- **🧠 通达信公式引擎与智能加速**：内置大量通达信常用函数与动态参数，支持公式源码编辑、语法与未实现函数检查、`.tn6` 导入导出、CBO 分支重排及区间惰性短路。
- **📊 专业财务与复权数据支持**：原生衔接通达信本地数据、前复权、行业与概念归类，并支持财务数据惰性按需加载。
- **🎯 高效结果视图与客户端联动**：支持列冻结、`Ctrl` + 点击多级排序、分组与单列顺序记忆、CSV 导出、定时选股与双击/快捷联动通达信看盘。
- **🖥️ 原生桌面体验与系统兼容**：基于 Rust 原生编译，面向 Windows（`x86_64` / `i686` MSVC），并提供 `win7` 兼容特性选项。
