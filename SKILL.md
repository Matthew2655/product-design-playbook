---
name: product-design-playbook
description: "工业级消费硬件0→1多岗位研发全流程规则与强约束提示词库（PM/MKT/EE/ME/ID/FW/QA），内嵌SSOT单一真理源、四大工业结构与配合铁律、顶尖3D CAD参数化验证闭环，以及拓竹Bambu Lab X2D工程样机与工作室快打样规范。适用于任何硬件新产品立项、多智能体任务组协作、结构/外观/电气/固件评审与工程样机落地。"
---

# 产品设计流程规则（Hardware Product Design Playbook）

本技能用于将多岗位 AI 协作从“纸上谈兵、跨岗打架、装不进去”升级为**每环节 1～2 次必成的工业级工程样机流水线**（依托工作室全工具 + 次日达 + 拓竹 Bambu Lab X2D + CAD/仿真工具链，约 2 周可顺畅完成 0→1 工程样机）。

## 激活后如何按需加载文件（避免上下文冗余）

1. **立项或统筹全局时**：先读 [docs/01_workflow_and_x2d_spec.md](docs/01_workflow_and_x2d_spec.md)，并把 [templates/00_SSOT_CONTRACT.yaml](templates/00_SSOT_CONTRACT.yaml) 与 [templates/00_WORKSHOP_STANDARD_LIBRARY.yaml](templates/00_WORKSHOP_STANDARD_LIBRARY.yaml) 复制到目标项目根目录初始化。
2. **派发或扮演具体岗位时**：必读 [prompts/00_universal_guardrails.md](prompts/00_universal_guardrails.md)，再加载对应单岗位提示词：
   - PM 总控架构师：[prompts/role0_pm_architect.md](prompts/role0_pm_architect.md)
   - MKT 市场与产品定义官：[prompts/role1_mkt_prd.md](prompts/role1_mkt_prd.md)
   - EE 元器件与硬件架构师：[prompts/role2_ee_electronics.md](prompts/role2_ee_electronics.md)
   - ME 主结构与拓竹 X2D 工程师：[prompts/role3_me_mechanical_x2d.md](prompts/role3_me_mechanical_x2d.md)
   - ID 工业外观与 CMF 设计师：[prompts/role4_id_industrial_cmf.md](prompts/role4_id_industrial_cmf.md)
   - QA 制造审计与装配验证官：[prompts/role5_qa_audit_validation.md](prompts/role5_qa_audit_validation.md)
   - FW 嵌入式固件与控制官：[prompts/role6_fw_firmware.md](prompts/role6_fw_firmware.md)

## 核心不可违背底线（Top 5 铁律）
1. **工业生产与工程常识总原则**：无浮空悬空件、无零壁厚纸片面、无割线锐边、密封必有压缩限位槽、严格遵守国标与水/电/热/重力常识。
2. **单一真理源（SSOT）**：所有跨岗参数唯 `00_SSOT_CONTRACT.yaml` 马首是瞻，冲突走 ECR 变更升级版本，绝不允许私自改数。
3. **四大结构与配合硬铁律**：① BOM 每个元器件 100% 有合理固定承载结构（零缺失销项）；② 线路/管路/流体通道全链路实体化（线槽/卡扣/防拉脱/分槽隔离）；③ 元器件两两功能性咬合配合核验；④ 彻底排雷装配死锁（瓶中船）、防水与散热冲突及运动干涉。
4. **三大防返工前置关**：外购大件到货必经游标卡尺实测回填 → 装壳前必过工作室桌面裸机点亮 → 整壳打印前必过拓竹 X2D 30 分钟局部试样块（Test Coupons）公差校准。
5. **可证伪 CAD 交付闭环**：参数化派生 + Epsilon 防共面 + 倒圆后接口回归复检 + 自动化几何断言（Claims）+ 内部剖面图（Cross-Section）+ STEP/STL 导出回环校验，严禁空气路径与偷删特征。
