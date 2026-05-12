# 贡献指南

感谢你对长赢指数基金投资 Skill 的关注！我们欢迎所有形式的贡献。

## 🤝 如何贡献

### 报告问题

如果你发现了问题或有改进建议：

1. 在 [Issues](https://github.com/YOUR_USERNAME/changying-index-fund-skill/issues) 中搜索是否已有类似问题
2. 如果没有，创建一个新的 Issue
3. 清楚地描述问题或建议
4. 如果可能，提供复现步骤或示例

### 提交代码

1. **Fork 本仓库**
   ```bash
   # 点击 GitHub 页面右上角的 Fork 按钮
   ```

2. **克隆你的 Fork**
   ```bash
   git clone https://github.com/YOUR_USERNAME/changying-index-fund-skill.git
   cd changying-index-fund-skill
   ```

3. **创建特性分支**
   ```bash
   git checkout -b feature/your-feature-name
   ```

4. **进行修改**
   - 遵循现有的代码风格
   - 添加必要的注释
   - 更新相关文档

5. **提交改动**
   ```bash
   git add .
   git commit -m "feat: 添加某某功能"
   ```

6. **推送到你的 Fork**
   ```bash
   git push origin feature/your-feature-name
   ```

7. **创建 Pull Request**
   - 在 GitHub 上打开你的 Fork
   - 点击 "New Pull Request"
   - 填写 PR 描述，说明你的改动

## 📝 提交信息规范

我们使用 [Conventional Commits](https://www.conventionalcommits.org/) 规范：

- `feat:` 新功能
- `fix:` 修复 bug
- `docs:` 文档更新
- `style:` 代码格式调整
- `refactor:` 代码重构
- `test:` 测试相关
- `chore:` 构建/工具相关

示例：
```
feat: 添加美股指数基金配置建议
fix: 修正PE百分位计算错误
docs: 更新2023年实战案例
```

## 🎯 贡献方向

### 1. 补充实战案例

如果你有自己的指数基金投资经验，欢迎分享：

- 成功的投资案例
- 失败的教训
- 特殊市场环境下的应对策略

**格式**：
```markdown
### YYYY年：市场环境描述

**市场环境**：简要描述

**操作策略**：
- 具体操作1
- 具体操作2

**成果/教训**：
- 结果描述
```

### 2. 添加数据分析工具

欢迎贡献：

- PE/PB 估值查询脚本
- 自动化定投提醒工具
- 持仓分析工具
- 再平衡计算器

**要求**：
- 代码清晰易懂
- 添加使用说明
- 提供示例

### 3. 改进文档

- 修正错别字
- 补充说明
- 添加图表
- 翻译成其他语言

### 4. 开发自动化脚本

欢迎贡献：

- 定投提醒脚本
- 估值监控脚本
- 再平衡计算脚本
- 持仓分析脚本

**目录结构**：
```
scripts/
├── valuation_monitor.py    # 估值监控
├── rebalance_calculator.py # 再平衡计算
└── portfolio_analyzer.py   # 持仓分析
```

## 🔍 代码审查

所有 Pull Request 都会经过审查：

- 代码质量
- 文档完整性
- 测试覆盖
- 与项目目标的一致性

审查过程中可能会有反馈和修改建议，请耐心配合。

## 📖 文档规范

### Markdown 格式

- 使用标准 Markdown 语法
- 代码块指定语言
- 表格对齐
- 链接有效

### 中文排版

遵循 [中文文案排版指北](https://github.com/sparanoid/chinese-copywriting-guidelines)：

- 中英文之间加空格
- 中文与数字之间加空格
- 使用全角标点符号
- 专有名词使用正确大小写

示例：
```
✅ 我持有 510050 上证 50ETF，目前盈利 10%
❌ 我持有510050上证50ETF,目前盈利10%
```

## 🌍 国际化

欢迎将文档翻译成其他语言：

1. 在 `docs/` 目录下创建语言子目录
2. 翻译 README.md 和 SKILL.md
3. 保持格式和结构一致

示例：
```
docs/
├── en/
│   ├── README.md
│   └── SKILL.md
├── ja/
│   ├── README.md
│   └── SKILL.md
└── zh-TW/
    ├── README.md
    └── SKILL.md
```

## ⚠️ 注意事项

### 投资建议

- ❌ 不要提供具体的买卖建议（"现在买入某某基金"）
- ❌ 不要保证收益（"这个方法一定赚钱"）
- ✅ 分享方法论和思考框架
- ✅ 提供历史数据和案例分析
- ✅ 强调风险和免责声明

### 数据来源

- 引用数据时注明来源
- 使用公开可查的数据
- 不要使用未经验证的数据

### 个人信息

- 不要在代码或文档中包含个人敏感信息
- 不要泄露他人的投资数据
- 案例分析时可以匿名化处理

## 🎁 贡献者

感谢所有贡献者！你的名字将出现在 [CONTRIBUTORS.md](CONTRIBUTORS.md) 中。

## 📞 联系方式

如有任何问题，欢迎通过以下方式联系：

- GitHub Issues
- 微信：AI PMAndy
- 邮箱：supera6@qq.com

---

**再次感谢你的贡献！让我们一起完善这个项目，帮助更多人实现财富自由。🚀**
