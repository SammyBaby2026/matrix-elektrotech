# Codex 开发指令 - Matrix Elektrotech 样品站

## 项目概述

**项目名称**: Matrix Elektrotech  
**类型**: 工业电池充电器 + 定制锂电池 + OEM电力电子 B2B 品牌官网  
**目标**: 完整的10页样品站前端开发  
**风格**: 现代工业 B2B，不是 EV 公共充电站，也不是消费电子

**核心仓库**: https://github.com/SammyBaby2026/matrix-elektrotech  
**规划文档**: `SITE_PLANNING_V2.md` (同仓库内)

---

## 开发优先级（按重要程度排序）

### P0 - 必须完成（首页 + 4个核心页面）
1. **Home** (index.html) - 首页，品牌门面
2. **Chargers** - 核心产品页，展示 NOVA / ATLAS 系列
3. **Batteries** - 定制锂电池系统
4. **OEM / Engineering** - 工程服务能力
5. **Applications** - 应用场景展示

### P1 - 必须完成（辅助页面）
6. **About** - 关于我们
7. **Contact** - 联系表单
8. **Downloads** - 资料下载中心
9. **FAQ** - 常见问题

### P2 - 优化迭代
10. 响应式适配细化
11. 动画/交互优化
12. 性能优化

---

## 设计系统（必须严格遵守）

### 色彩方案
```css
--primary: #1A237E;        /* 深工业蓝 - 主色 */
--primary-dark: #0D1245;   /* 更深蓝 - Hero背景 */
--accent: #0066CC;         /* 电蓝 - 链接/高亮 */
--accent-orange: #FF6B35;  /* 能量橙 - CTA按钮 */
--bg-light: #F5F7FA;       /* 浅灰蓝 - 背景 */
--bg-dark: #1a1a2e;        /* 深色 - Footer */
--text-primary: #212529;   /* 主要文字 */
--text-secondary: #6c757d; /* 次要文字 */
--border: #E0E0E0;         /* 边框 */
```

### 字体
- **标题**: Inter, sans-serif (粗体 700)
- **正文**: Inter, sans-serif (常规 400)
- **技术数据**: SF Mono, monospace

### 布局
- **最大宽度**: 1200px
- **间距基准**: 8px 倍数
- **卡片圆角**: 4px（工业感，不圆角）
- **大留白**: 工业B2B需要呼吸空间

---

## 关键开发要求

### 1. 页面结构完整性
每页必须包含：
- **Header**: Logo + 主导航（Chargers, Batteries, OEM, Applications, Downloads, About, Contact）
- **Page Header**: 页面标题 + 副标题
- **内容区块**: 按 V2 文档的模块顺序
- **CTA**: 每页底部回到 "Request a Quote"
- **Footer**: 版权 + 链接

### 2. 工业品牌气质（重点）
✅ **要做的**:
- 大留白、清晰层级
- 参数表整洁（技术数据易读）
- 卡片统一、模块化
- 深色 Hero + 白色内容区对比
- 工业设备/电池/充电器相关图片（可用 Unsplash 占位）

❌ **不要做的**:
- 花哨动画、过度设计
- 消费电子风格（太亮/太圆/太活泼）
- EV充电站平台感（不要像 Tesla Supercharger 官网）
- 文字密密麻麻堆叠

### 3. CTA 逻辑统一
**主 CTA**: "Request a Quote"（橙色按钮）  
**次 CTA**: "Talk to Engineering" / "Download Datasheet" / "Explore Products"

每页最后必须有：
> "Send us your battery data. We'll recommend the right charging solution."

### 4. 表单布局（Contact 页）
必须字段：
- Company
- Name
- Email
- Phone
- Application (下拉选择)
- Battery Chemistry
- Battery Voltage
- Battery Capacity
- Message
- Submit Button

### 5. 参数表样式（Chargers / Batteries 页）
要求：
- 表格边框清晰
- 表头深色背景
- 行交替色或悬停效果
- 技术数据等宽字体
- 响应式：小屏幕横向滚动

---

## 占位符使用规范

对于未确认内容，**使用清晰的结构占位，不要自行虚构**：

### ✅ 正确的占位方式
```html
<!-- 产品参数表 -->
<table class="specs-table">
  <tr>
    <th>Parameter</th>
    <th>NOVA Series</th>
    <th>ATLAS IP65</th>
  </tr>
  <tr>
    <td>Input Voltage</td>
    <td>[To be confirmed]</td>
    <td>[To be confirmed]</td>
  </tr>
  <!-- 更多行... -->
</table>

<!-- 下载列表 -->
<ul class="download-list">
  <li>
    <span class="filename">[Product Datasheet - Pending]</span>
    <span class="filetype">PDF</span>
    <button disabled>Download</button>
  </li>
</ul>
```

### ❌ 不要做的
- 不要编造假参数（"Output: 22kW" 如果未确认）
- 不要编造假公司历史（"Founded in 2009" 如果未确认）
- 不要编造假下载文件名

---

## 页面详细要求（按 V2 文档）

### Home 首页
1. **Hero**: 深蓝背景，大标题 "Programmable Industrial Battery Chargers..."
2. **Trust Bar**: Austrian Support / Local Stock / Custom Profiles / OEM Capability
3. **Core Solutions**: 4个卡片（Industrial Chargers / IP65 / Batteries / OEM）
4. **Applications Overview**: 8个应用场景图标列表
5. **Why Matrix**: 4个要点（Battery-specific / Industrial functionality / Local support / OEM）
6. **Featured Products**: NOVA / ATLAS / Custom Batteries
7. **OEM Preview**: 工程能力简介
8. **Downloads Preview**: 资料下载入口
9. **Final CTA**: Request a Quote

### Chargers 页
1. **Hero**: 标题 + 副标题 + CTA
2. **Intro**: "Charging solutions built around battery behavior"
3. **Platform Features**: 6个特性（Selectable profiles / Configurable stages / Wake-up / Stop criteria / Auto restart / Optional interfaces）
4. **Product Families**: 4个产品卡片（NOVA / ATLAS / Compact / Custom）
5. **Selection Support**: 如何选充电器的指引
6. **Final CTA**

### Batteries 页
1. **Hero**: Custom Lithium Battery Packs
2. **Focus Areas**: LiFePO4 / BMS / CAN-Bluetooth / Custom dimensions
3. **Product Types**: Standard packs / Application-specific / OEM systems
4. **Final CTA**: Talk to Engineering

### OEM / Engineering 页
1. **Hero**: Custom Development
2. **Capabilities**: Custom chargers / Batteries / Lab power supplies / Electronic loads / Power electronics
3. **Workflow**: 6步流程（Requirement → Concept → Engineering → Validation → Production → Support）
4. **Final CTA**: Start Your Project

### Applications 页
8个应用场景，每个包含：
- 图标
- 标题
- 简短描述
- 适用产品提示

### About 页
- Austrian customer support
- Local stock in Villach
- Asian manufacturing collaboration
- OEM project handling
- **不虚构**：没有成立年份、没有 50+ countries、没有 Germany offices

### Contact 页
- 左侧：详细表单（带技术字段）
- 右侧：联系信息 + 地图占位

### Downloads 页
- 分类：Datasheets / Manuals / Software / CAD / Certificates
- 文件列表（占位符）

### FAQ 页
- 8个问题（按 V2 文档）
- Accordion 折叠效果

---

## 技术规范

### 响应式断点
```css
Desktop: 1200px+
Tablet: 768px - 1199px
Mobile: < 768px
```

### 性能目标
- First Contentful Paint: < 1.5s
- 图片使用 WebP（fallback JPEG）
- CSS/JS 最小化（可选）

### SEO 基础
- 每页唯一 Title
- Meta description
- Alt text 所有图片
- 语义化 HTML（header, nav, main, section, footer）

---

## 图片资源

现阶段使用占位图：
- **Unsplash**: https://unsplash.com （搜索 industrial, battery, charger, manufacturing）
- **Placeholder**: 灰色背景 + 文字 "[Product Image]"
- **图标**: Font Awesome 或 Heroicons

**注意**: 最终产品图需要客户提供，现在用高质量工业风格占位图即可。

---

## 禁止事项（反复强调）

❌ **不要做成 EV 公共充电站平台**
- 不要有 "Fast Charging Network" / "Highway Charging" 等文案
- 不要有 Tesla Supercharger 风格的视觉

❌ **不要做成消费电子官网**
- 不要太多动画/渐变/圆角
- 不要太亮/太活泼的颜色
- 不要手机 App 风格的 UI

❌ **不要虚构数据**
- 参数用 [To be confirmed] 占位
- 公司历史不要编
- 下载文件不要编假名

---

## 交付标准

### 第一版交付（MVP）
- [ ] 10 个页面全部可浏览
- [ ] 导航可点击跳转
- [ ] 基础样式统一
- [ ] CTA 按钮有响应（可 placeholder）
- [ ] 响应式基本可用

### 第二版交付（优化）
- [ ] 动画/交互细化
- [ ] 响应式完美适配
- [ ] 性能优化
- [ ] 代码清理

---

## 参考资源

**规划文档**（同仓库）: `SITE_PLANNING_V2.md`  
**现有代码**: `index.html` / `css/style.css`（可作为起点）  
**设计风格参考**:
- ABB (new.abb.com) - 工业电气
- Siemens (siemens.com) - 工业自动化
- Phoenix Contact (phoenixcontact.com) - 工业连接技术

---

## 问题反馈

开发过程中任何问题，请在此仓库开 Issue 或联系项目负责人。

**项目状态**: 可开发的内容架构稿（第一版样品站）  
**后续迭代**: 根据反馈调整文案和设计

---

*指令版本: 1.0*  
*更新日期: 2026-03-10*  
*基于: V2 规划文档 + 补充说明*
