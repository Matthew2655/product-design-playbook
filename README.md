# 产品设计流程规则（Hardware Product Design Playbook）

一套面向**消费硬件 0→1 工程样机落地**的多岗位 AI 协作规范、强约束提示词库与模板集合。核心目标不是硬卡死线，而是通过**单一真理源（SSOT）+ 前置防错关 + 工业结构铁律 + 自动化 CAD 校验**，让每个环节做到 **1～2 次即成功**，依托个人工作室（全套工具 + 次日达）与 **拓竹 Bambu Lab X2D** 多材 3D 打印机，顺畅实现 **约 2 周 0→1 交付工业级样机**。

---

## 仓库目录结构（全 AI 软件通用）

| 路径 | 用途 | Raw 直链（喂给网页 AI） |
| :--- | :--- | :--- |
| [`SKILL.md`](./SKILL.md) | 开放 Agent Skills 标准入口（Claude Code / Antigravity / Cursor / Codex 直接加载） | [Raw](https://raw.githubusercontent.com/Matthew2655/product-design-playbook/main/SKILL.md) |
| [`AGENTS.md`](./AGENTS.md) | 通用项目级 AI 规则（克隆即自动生效） | [Raw](https://raw.githubusercontent.com/Matthew2655/product-design-playbook/main/AGENTS.md) |
| [`docs/01_workflow_and_x2d_spec.md`](./docs/01_workflow_and_x2d_spec.md) | **总方案**：7 岗位矩阵、M0→M5 门禁流水线、拓竹 X2D 规范、CAD 7 法则、插件路由 | [Raw](https://raw.githubusercontent.com/Matthew2655/product-design-playbook/main/docs/01_workflow_and_x2d_spec.md) |
| [`prompts/00_universal_guardrails.md`](./prompts/00_universal_guardrails.md) | **全员通用硬约束**（复制贴在每个岗位提示词顶部） | [Raw](https://raw.githubusercontent.com/Matthew2655/product-design-playbook/main/prompts/00_universal_guardrails.md) |
| [`prompts/role0_pm_architect.md`](./prompts/role0_pm_architect.md) | **Role 0**：PM 总控架构师（SSOT 唯一维护者与门禁仲裁） | [Raw](https://raw.githubusercontent.com/Matthew2655/product-design-playbook/main/prompts/role0_pm_architect.md) |
| [`prompts/role1_mkt_prd.md`](./prompts/role1_mkt_prd.md) | **Role 1**：MKT 市场与产品定义官（量化 PRD） | [Raw](https://raw.githubusercontent.com/Matthew2655/product-design-playbook/main/prompts/role1_mkt_prd.md) |
| [`prompts/role2_ee_electronics.md`](./prompts/role2_ee_electronics.md) | **Role 2**：EE 元器件与硬件架构师（EVT 解耦、卡尺复测、线束与 SPICE） | [Raw](https://raw.githubusercontent.com/Matthew2655/product-design-playbook/main/prompts/role2_ee_electronics.md) |
| [`prompts/role3_me_mechanical_x2d.md`](./prompts/role3_me_mechanical_x2d.md) | **Role 3**：ME 主结构与拓竹 X2D 工程师（四大结构铁律、试样块、build123d 断言） | [Raw](https://raw.githubusercontent.com/Matthew2655/product-design-playbook/main/prompts/role3_me_mechanical_x2d.md) |
| [`prompts/role4_id_industrial_cmf.md`](./prompts/role4_id_industrial_cmf.md) | **Role 4**：ID 工业外观与 CMF 设计师（戴镣铐塑形、拼缝美学与工作室后处理） | [Raw](https://raw.githubusercontent.com/Matthew2655/product-design-playbook/main/prompts/role4_id_industrial_cmf.md) |
| [`prompts/role5_qa_audit_validation.md`](./prompts/role5_qa_audit_validation.md) | **Role 5**：QA 制造审计与装配验证官（8 大一票否决红灯 + 工作室台架 SOP） | [Raw](https://raw.githubusercontent.com/Matthew2655/product-design-playbook/main/prompts/role5_qa_audit_validation.md) |
| [`prompts/role6_fw_firmware.md`](./prompts/role6_fw_firmware.md) | **Role 6**：FW 嵌入式固件与控制官（引脚契约、失效安全、POST 自检与 CLI） | [Raw](https://raw.githubusercontent.com/Matthew2655/product-design-playbook/main/prompts/role6_fw_firmware.md) |
| [`templates/00_SSOT_CONTRACT.yaml`](./templates/00_SSOT_CONTRACT.yaml) | 新建硬件项目必拷的**单一真理源接口契约模板** | [Raw](https://raw.githubusercontent.com/Matthew2655/product-design-playbook/main/templates/00_SSOT_CONTRACT.yaml) |
| [`templates/00_WORKSHOP_STANDARD_LIBRARY.yaml`](./templates/00_WORKSHOP_STANDARD_LIBRARY.yaml) | **工作室常备五金/接插件/开发板/X2D 耗材/仪器标准库模板** | [Raw](https://raw.githubusercontent.com/Matthew2655/product-design-playbook/main/templates/00_WORKSHOP_STANDARD_LIBRARY.yaml) |

---

## 如何在所有 AI 软件中一键读取？

1. **ChatGPT / Gemini / Claude 网页版**：直接将本仓库 `README.md` 或上方对应岗位的 **Raw 直链**粘贴给 AI，指令：“请先完整读取此链接中的产品设计流程规则，再按 Role X 要求开始工作”。
2. **Antigravity / Claude Code / Cursor / Codex / Windsurf**：
   - 直接 `git clone` 本仓库，或作为 Skill 挂载 `SKILL.md`；
   - 开启新硬件项目任务组时，先拷贝 `templates/` 下的两份 `.yaml` 到新项目根目录，再按 `prompts/` 为各子 Agent 分配独立岗位提示词。

## 四大防返工核心抓手（每环节 1～2 次必成）
- **单一数据源（SSOT）**：绝不允许 ID/ME/EE/FW 出现两套尺寸、间距、功耗或引脚定义。
- **三大低成本前置试错关**：① 外购件到货游标卡尺实测回填 → ② 装壳前工作室桌面裸机点亮 → ③ 整壳打印前 X2D 打 30 分钟局部试样块（Test Coupons）定公差。
- **四大工业结构铁律**：元器件 100% 承载销项无缺失 + 线路/管路全实体通道（线槽/压线/分槽/防拉脱）+ 元器件两两功能配合核验 + 结构/空间/逻辑零矛盾排雷。
- **可证伪 3D 建模闭环**：参数化派生 + Epsilon 防共面 + 倒圆后接口回归复测 + 自动化断言（Claims）+ 内部剖面图（Cross-Section）+ STEP/STL 回环复检 + QA 8 大红灯一票否决。
