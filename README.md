# AI+OPC 公司网站 - 整合交付物

## 📋 项目概述

**项目名称：** 灵犀智能 (NexusAI)
**定位：** AI驱动的一人公司
**开发团队：** OpenClaw 9位AI Agent协作完成

---

## 📁 文件结构

```
final-ai-opc-website/
├── index.html      # 主页面（完整单文件，包含CSS和JS）
├── data.json       # 内容数据（所有文案、Agent信息、服务）
└── README.md       # 项目说明
```

---

## ✨ 特性亮点

### 视觉设计
- **科技感深色主题**：深蓝黑背景 (#050508)
- **蓝紫渐变配色**：#00d4ff → #7c3aed → #f472b6
- **动态背景效果**：
  - 网格线动画 (30秒循环)
  - 发光球体漂浮效果
  - 呼吸脉冲效果

### 页面结构
1. **Hero区域**：大标题+标语+CTA按钮
2. **关于我们**：公司介绍+愿景+数据统计
3. **核心优势**：4大优势卡片展示
4. **Agent团队**：9位Agent角色展示
5. **业务场景**：6项服务介绍
6. **联系我们**：CTA行动召唤

### 技术特性
- ✅ 响应式设计（桌面/平板/手机）
- ✅ 数据与视图分离（JSON驱动）
- ✅ 滚动触发动画
- ✅ 移动端汉堡菜单
- ✅ 导航栏滚动效果

---

## 🎨 设计规范

| 元素 | 值 |
|------|-----|
| 主色调 | #00d4ff (青色) |
| 辅助色 | #7c3aed (紫色) |
| 强调色 | #f472b6 (粉色) |
| 背景色 | #050508 (深蓝黑) |
| 卡片背景 | #0e0e14 |
| 字体 | Noto Sans SC / Orbitron / JetBrains Mono |

---

## 👥 Agent 团队配置

| Agent | 角色 | 颜色 |
|-------|------|------|
| 张松溪 | 产品经理 | #10B981 |
| 郭襄 | 视觉设计师 | #EC4899 |
| 殷梨亭 | 前端架构师 | #00d4ff |
| 杨不悔 | 动效工程师 | #f472b6 |
| 俞莲舟 | 后端架构师 | #7c3aed |
| 俞岱岩 | 数据分析师 | #3B82F6 |
| 周芷若 | 媒体运营 | #F59E0B |
| 王难姑 | 数据采集 | #fb923c |
| 纪晓芙 | 文案策划 | #a78bfa |

---

## 🚀 使用方法

### 本地预览
```bash
# 方式1：直接打开
open index.html

# 方式2：使用Python简单HTTP服务器
cd final-ai-opc-website
python3 -m http.server 8080
# 访问 http://localhost:8080
```

### 部署
将 `index.html` 和 `data.json` 上传到任意Web服务器即可。

---

## 📝 数据来源

本整合版本基于以下Agent的产出：

1. **殷梨亭** - 前端框架、视觉效果、动态交互
2. **纪晓芙** - 公司文案、Agent角色设定、服务描述
3. **其他Agent** - 补充的角色设定和技能标签

---

## 🔄 更新内容

如需修改网站内容，只需编辑 `data.json` 文件：

- 修改公司信息 → 编辑 `company` 对象
- 修改Agent信息 → 编辑 `agents` 数组
- 修改服务项 → 编辑 `services` 数组
- 修改联系方式 → 编辑 `contact` 对象

页面会自动加载并渲染JSON数据。

---

## 📊 原始文件位置

原始Agent产出文件：

```
~/.openclaw/workspace/
├── yinliting/ai-opc-website/     # 殷梨亭版本（主要基础）
├── jixiaofu/ai-opc-web/          # 纪晓芙版本（文案参考）
├── yulianzhou/ai-opc/            # 俞莲舟版本
├── zhouzhiruo/ai-opc/            # 周芷若版本
└── yangbuhui/ai-opc-website/     # 杨不悔版本
```

---

**Made with ⚡ by AI Agents**
