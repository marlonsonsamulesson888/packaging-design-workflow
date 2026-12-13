# Packaging Design Workflow

面向不锈钢餐具和彩盒项目的 AI 协作流程技能：来稿与需求 → 多方向比较 → 选择与精修 → 多角度和灯光 → 印刷版面检查与交付。

这是流程技能，不是在线设计网站，也不是一键生成可直接生产文件的程序。图像生成、三维建模、排版软件及工厂审核需由使用环境提供。

## 使用
将本仓库内容放入支持 SKILL.md 的工具所读取的技能目录，目录名保持 packaging-design-workflow。请遵循所用工具的安装方式。

示例请求：“使用 packaging-design-workflow，依据我提供的餐具照片与已确认刀模，先整理需求并做两个可比方向；选定后再精修，最终给出印前待确认清单。”

- 入口： [SKILL.md](SKILL.md)
- 阶段和版本记录： [references/project-record.md](references/project-record.md)
- 印刷交付检查： [references/print-gates.md](references/print-gates.md)
- 防返工检查与公开技能索引： [references/avoid-rework.md](references/avoid-rework.md)

只做局部改稿时从当前阶段开始，不重复已经确认的工作。没有图像或编辑工具时，技能会区分能够提供的方案和无法生成的成品。

## 相关独立技能
- [商品场景图保真与交付](skills/product-scene-fidelity/SKILL.md)：以实物参考校准造型、开合和尺度，再做商品场景图及交付验收。安装时只复制这一技能的同名子目录；本仓库的 MIT 许可适用。

- [包装效果图分工审核](skills/packaging-render-review/SKILL.md)：按结构、图文/产品、材质/摄影核成图，返修后复验；不替代印前放行。
- [包装项目流程、任务分流与验收卡](references/production-review-workflow.md)：从现有阶段开工，分开记录视觉、结构与生产结论。

## 可选配合
[包装三维校对](https://github.com/marlonsonsamulesson888/packaging-3d-proofread) 和 [产品灯光库](https://github.com/marlonsonsamulesson888/product-lighting-library) 可独立安装；本仓库不复制其图片或代码，也不自动安装任何工具、字体或模型。

## 验证
已做静态内容检查与独立场景推演，未做实际生产验证。范围和未完成项见 [VALIDATION.md](VALIDATION.md)。

## 发布范围与许可
本版本仅含为此公开流程新写的说明和空白记录模板，不附客户文件、品牌素材、项目记录或本机工具。第三方素材须另行核实使用与公开权限。

本仓库原创文档与空白模板采用 [MIT 许可证](LICENSE)，版权人：Marlonson Samulesson。允许商业使用、修改及再分发，须保留许可证要求的版权声明与许可声明。

本许可不授予任何第三方软件、字体、模型、品牌或客户素材的权利；关联仓库按各自许可证使用。