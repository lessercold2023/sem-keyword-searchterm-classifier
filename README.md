[README.md](https://github.com/user-attachments/files/30770754/README.md)
# 网易跨境浏览器 SEM 分类 Skills

百度搜索广告「网易跨境浏览器」关键词 & 搜索词的分类规则集（Claude/Agent Skill 格式）。

## 目录

```
skills/
└── keyword-classifier/     # 关键词/搜索词分类 Skill
    └── SKILL.md            # 完整规则（10计划 / 45单元 / 搜索词标注 / 16条防坑清单）
```

## 包含的 Skill

### keyword-classifier（关键词分类）

对网易跨境浏览器百度 SEM 搜索广告的关键词/搜索词按投放场景分类：

- **计划层级**：PC-品牌 / PC-竞品 / PC-通用 / 新增-工具 / 新增-电商通用 / PC-电商agent / 新增-培训（10 个计划）
- **单元层级**：约 45 个推广组（竞品单列 / 指纹族 / VPS族 / 跨境电商族 等）
- **搜索词标注**：标3=否词、标4=降价、不标=保留（含"竞品浏览器≠跨境工具/助手"等关键规则）
- **规则来源**：Mentor 模板 muban.xlsx + 关键词8.4 手工深化 + 搜索词8.4 实际账户

## 使用方法

在支持 Claude Skills 的客户端中，将 `skills/` 目录放入技能目录，或在提示词中引用该 Skill 后，即可按这套规则自动完成分类。

## 维护

规则以「搜索词8.4 实际账户 > 关键词8.4 手工深化 > Mentor 模板」为优先级，改动前请先确认来源。
