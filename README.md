# PDA Design System Registry

AI 组件库设计规范仓库。

## 目录结构

```
design-registry/
├── README.md
├── registry.json              # 组件索引
├── tokens/                    # 设计变量
│   ├── colors.md              # 色彩系统（7 大系列）
│   ├── typography.md          # 字体排版
│   ├── spacing.md             # 间距
│   └── motion.md              # 动效原则
├── guidelines/                # 设计原则
│   ├── role.md                # AI 角色定义
│   ├── layout.md              # 布局原则
│   ├── anti-patterns.md       # 反模式
│   └── accessibility.md       # 无障碍访问
├── components/                # 组件规范
│   ├── modal-container.md     # 弹窗容器（5 种状态变体）
│   ├── primary-button.md      # 主按钮
│   ├── ghost-button.md        # 幽灵按钮
│   ├── floating-bottom-button.md  # 底部悬浮按钮
│   ├── navbar-default.md      # 导航栏默认
│   ├── navbar-tabs.md         # 导航栏带标签栏
│   ├── navbar-members.md      # 导航栏带成员统计
│   ├── navbar-search.md       # 导航栏带搜索框
│   ├── input-field.md         # 输入框
│   ├── scan-input.md          # 扫描框
│   └── select-button.md       # 多选按钮
└── icons/                     # 图标库（335 个 SVG）
    ├── index.json             # 图标分类索引
    ├── icon_add.svg           # 命名规则: icon_{name}.svg
    ├── icon_add_outline.svg   # 描边变体: icon_{name}_outline.svg
    └── ...
```

## 使用方式

### 通过 CLI

```bash
# 添加组件
npx @pda-design/cli add modal-container

# 添加图标
npx @pda-design/cli add icon:add_outline
npx @pda-design/cli add icon:arrow_down

# 添加图标（指定框架）
npx @pda-design/cli add icon:search --framework vue

# 列出所有组件和图标
npx @pda-design/cli list

# 添加设计变量
npx @pda-design/cli add tokens/colors

# 初始化所有 design tokens
npx @pda-design/cli init
```

### 直接引用

在 AI 编码工具中引用此仓库的 markdown 文件作为设计规范上下文。

## 图标库

共 **335** 个 SVG 图标，48×48 viewBox，`fill="currentColor"` 支持颜色继承。

### 命名规则

| 格式 | 说明 | 示例 |
|------|------|------|
| `icon_{name}.svg` | 填充变体（默认） | `icon_add.svg` |
| `icon_{name}_outline.svg` | 描边变体 | `icon_add_outline.svg` |

### 分类

| 分类 | 数量 | 说明 |
|------|------|------|
| action | 59 | 操作类：添加、关闭、删除、编辑、搜索等 |
| other | 46 | 通用图标 |
| data | 28 | 数据类：图表、列表、分析等 |
| device | 27 | 设备类：手机、电脑、相机等 |
| status | 27 | 状态类：成功、警告、提示、加载等 |
| arrow | 25 | 箭头类：方向指示箭头 |
| finance | 20 | 金融类：支付、钱包、银行等 |
| communication | 19 | 通讯类：电话、消息、蓝牙、WiFi等 |
| people | 18 | 人物类：用户、团队、人脸识别等 |
| navigation | 17 | 导航类：首页、菜单、地图等 |
| weather | 15 | 天气类：雨、雪、风、云等 |
| media | 14 | 媒体类：图片、预览、二维码等 |
| security | 14 | 安全类：锁、盾牌、指纹等 |
| transport | 6 | 交通类：卡车、飞机等 |

## 设计变量概览

- **主色：** `#6445D1` (Primary NO.6)
- **背景色：** `#FFFFFF` / `#EEEEEE`
- **文本色：** `#333333` / `#666666` / `#9E9E9E`
- **字体：** PingFang SC / OPPOSans (仅数字)
- **默认间距：** 16px
- **最大间距：** 32px
