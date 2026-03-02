# Figma Design Token 场景实例：电商Button系统

## 场景描述

一个电商平台的设计系统，需要建立统一的按钮设计规范，包括：
- **多种按钮类型**: Primary(主要)、Secondary(次要)、Danger(危险)
- **多种状态**: Default(默认)、Hover(悬停)、Active(激活)、Disabled(禁用)
- **多种尺寸**: Small、Medium、Large
- **深浅主题**: Light 和 Dark 模式
- **跨平台使用**: Web 和 Mobile

---

## 第一步：在 Figma 中创建 Design System

### 1.1 创建项目和文件

```
1. 打开 Figma → New File
2. 命名为 "E-Commerce Design System"
3. 邀请团队成员：design@company.com, dev@company.com
4. 复制文件链接保存
```

### 1.2 设置 Variables（变量）

#### 创建颜色变量

**打开 Variables 面板：** 右侧 Assets → Variables

**创建颜色集合 "Semantic Colors"：**

```
1. 点击 "+" 创建 Collection → "Semantic Colors"
2. 添加 Modes: "Light" 和 "Dark"
3. 在 "Light" Mode 下添加变量：
```

| 变量名 | 类型 | 值（Light） | 值（Dark） |
|--------|------|-----------|----------|
| color/button/primary/default | Color | #007AFF | #0A84FF |
| color/button/primary/hover | Color | #0051D5 | #147EFF |
| color/button/primary/active | Color | #004399 | #1A95FF |
| color/button/primary/disabled | Color | #CCCCCC | #555555 |
| color/button/secondary/default | Color | #F2F2F7 | #3A3A3F |
| color/button/secondary/hover | Color | #E8E8ED | #4A4A4F |
| color/button/secondary/active | Color | #D1D1D6 | #5A5A5F |
| color/button/danger/default | Color | #FF3B30 | #FF453A |
| color/button/danger/hover | Color | #FF1F0A | #FF5A4A |
| color/text/button-primary | Color | #FFFFFF | #FFFFFF |
| color/text/button-secondary | Color | #000000 | #FFFFFF |

**创建步骤：**
```
1. Variables 面板 → Semantic Colors
2. 点击 Light Mode
3. 点击 "+"
4. 输入变量名: color/button/primary/default
5. 选择 Color 类型
6. 设置颜色值: #007AFF
7. 点击 Dark Mode，设置相同变量的深色值
8. 重复步骤 3-7 创建所有颜色变量
```

#### 创建尺寸变量

**创建集合 "Sizing"：**

```
变量名 | 类型 | 值
-------|------|-----
size/button/padding-x/sm | Number | 8
size/button/padding-x/md | Number | 16
size/button/padding-x/lg | Number | 24
size/button/padding-y/sm | Number | 4
size/button/padding-y/md | Number | 8
size/button/padding-y/lg | Number | 12
size/button/height/sm | Number | 32
size/button/height/md | Number | 40
size/button/height/lg | Number | 48
size/border-radius | Number | 8
size/border-width | Number | 1
```

#### 创建字体变量

**创建集合 "Typography"：**

```
变量名 | 类型 | 值
-------|------|-----
typography/button/size | Number | 14
typography/button/weight | Number | 600
typography/button/line-height | Number | 20
```

---

## 第二步：在 Figma 中设计 Button 组件

### 2.1 创建主组件

#### 创建 "Button Primary Small" 组件

**步骤：**
```
1. 新建 Frame，宽 120px，高 32px
2. 右键 → "Component" → 确认
3. 在 Assets → Components 中看到该组件

4. 在 Frame 内添加 Rectangle：
   - 宽: 120px，高: 32px
   - Fill: 绑定变量 color/button/primary/default
   - Corner radius: 绑定变量 size/border-radius

5. 添加 Text "Button"：
   - Font size: 绑定变量 typography/button/size
   - Font weight: 600
   - Color: 绑定变量 color/text/button-primary
   - 垂直对齐: 中心

6. 右键 Frame → "Reset padding" → 设置 8, 4, 8, 4 (左上右下)
```

#### 创建组件变体 (Variants)

```
1. 选择 "Button Primary Small" 组件
2. 右侧 Design 面板 → 点击组件图标
3. "Add variant" → 创建属性:
   - Name: "Size"
   - Values: sm, md, lg
   
4. 继续 "Add variant":
   - Name: "State"
   - Values: default, hover, active, disabled
   
5. 继续 "Add variant":
   - Name: "Style"
   - Values: primary, secondary, danger

组件结构如下:
Button
├── Size=sm, State=default, Style=primary
├── Size=sm, State=hover, Style=primary
├── Size=sm, State=active, Style=primary
├── Size=sm, State=disabled, Style=primary
├── Size=sm, State=default, Style=secondary
├── ...更多组合
└── Size=lg, State=active, Style=danger
```

#### 为每个变体绑定变量

**对 "hover" 状态：**
```
1. 选择 "Size=sm, State=hover, Style=primary"
2. 选择背景矩形
3. Fill 颜色 → 绑定 color/button/primary/hover
```

**对 "disabled" 状态：**
```
1. 选择 "Size=sm, State=disabled, Style=primary"
2. 背景色 → 绑定 color/button/primary/disabled
3. 文本透明度降低为 50%
```

**对不同尺寸：**
```
Size=sm: height=32, padding=4/8
Size=md: height=40, padding=8/16
Size=lg: height=48, padding=12/24

右键 Frame → Reset padding
或在约束中绑定尺寸变量
```

---

## 第三步：创建原型交互

### 3.1 配置按钮交互

```
1. 打开 "Prototype" 标签
2. 选择 Primary 按钮组件
3. 点击 "+" 添加交互：
   - Trigger: On Click
   - Action: Navigate to [结果页面]
   - Animation: Fade
   - Duration: 300ms
```

### 3.2 创建交互流程

**示例：购物车加入流程**

```
Frame 1: Product Page
└─ Button "Add to Cart"
   ├─ On Click → Open Overlay "Success Dialog"
   │  └─ Button "Continue Shopping"
   │     └─ On Click → Close Overlay
   └─ Button "Checkout"
      └─ On Click → Navigate to Payment Page
```

### 3.3 使用变量驱动交互

**创建动态 UI 示例：**

```
1. 创建 STRING 变量 "button_state"，默认值 "add_to_cart"
2. 创建 NUMBER 变量 "cart_count"，默认值 0

3. 在 Text 层绑定变量：
   └─ Text: "Cart ({cart_count})"

4. 配置交互修改变量：
   └─ On Click Button
      ├─ Change variable "button_state" to "added"
      ├─ Change variable "cart_count" to 1
      └─ Change to variant "State=active"
```

---

## 第四步：导出 Token 到代码

### 4.1 导出 JSON 格式

**使用 Figma API 或插件导出：**

```json
{
  "Colors": {
    "Button": {
      "Primary": {
        "Default": {
          "light": {
            "value": "#007AFF",
            "type": "color"
          },
          "dark": {
            "value": "#0A84FF",
            "type": "color"
          }
        },
        "Hover": {
          "light": {
            "value": "#0051D5",
            "type": "color"
          },
          "dark": {
            "value": "#147EFF",
            "type": "color"
          }
        },
        "Active": {
          "light": {
            "value": "#004399",
            "type": "color"
          },
          "dark": {
            "value": "#1A95FF",
            "type": "color"
          }
        },
        "Disabled": {
          "light": {
            "value": "#CCCCCC",
            "type": "color"
          },
          "dark": {
            "value": "#555555",
            "type": "color"
          }
        }
      }
    }
  },
  "Sizing": {
    "Button": {
      "PaddingX": {
        "SM": { "value": "8px", "type": "sizing" },
        "MD": { "value": "16px", "type": "sizing" },
        "LG": { "value": "24px", "type": "sizing" }
      },
      "Height": {
        "SM": { "value": "32px", "type": "sizing" },
        "MD": { "value": "40px", "type": "sizing" },
        "LG": { "value": "48px", "type": "sizing" }
      },
      "BorderRadius": { "value": "8px", "type": "sizing" }
    }
  },
  "Typography": {
    "Button": {
      "FontSize": { "value": "14px", "type": "sizing" },
      "FontWeight": { "value": "600", "type": "number" },
      "LineHeight": { "value": "20px", "type": "sizing" }
    }
  }
}
```

### 4.2 生成 CSS 变量

**使用 Style Dictionary 转换：**

```bash
npm install -g style-dictionary

# 创建 config.json
{
  "source": ["tokens.json"],
  "platforms": {
    "web": {
      "transformGroup": "web",
      "buildPath": "output/",
      "files": [{
        "destination": "variables.css",
        "format": "css/variables"
      }]
    }
  }
}

# 运行
style-dictionary build
```

**生成的 CSS 变量：**

```css
:root {
  /* Light Theme */
  --color-button-primary-default: #007AFF;
  --color-button-primary-hover: #0051D5;
  --color-button-primary-active: #004399;
  --color-button-primary-disabled: #CCCCCC;
  --color-button-secondary-default: #F2F2F7;
  --color-button-secondary-hover: #E8E8ED;
  --color-button-secondary-active: #D1D1D6;
  --color-button-danger-default: #FF3B30;
  --color-button-danger-hover: #FF1F0A;
  --color-text-button-primary: #FFFFFF;
  --color-text-button-secondary: #000000;
  
  --size-button-padding-x-sm: 8px;
  --size-button-padding-x-md: 16px;
  --size-button-padding-x-lg: 24px;
  --size-button-padding-y-sm: 4px;
  --size-button-padding-y-md: 8px;
  --size-button-padding-y-lg: 12px;
  --size-button-height-sm: 32px;
  --size-button-height-md: 40px;
  --size-button-height-lg: 48px;
  --size-button-border-radius: 8px;
  
  --typography-button-size: 14px;
  --typography-button-weight: 600;
  --typography-button-line-height: 20px;
}

/* Dark Theme */
@media (prefers-color-scheme: dark) {
  :root {
    --color-button-primary-default: #0A84FF;
    --color-button-primary-hover: #147EFF;
    --color-button-primary-active: #1A95FF;
    --color-button-primary-disabled: #555555;
    --color-button-secondary-default: #3A3A3F;
    --color-button-secondary-hover: #4A4A4F;
    --color-button-secondary-active: #5A5A5F;
    --color-button-danger-default: #FF453A;
    --color-button-danger-hover: #FF5A4A;
    --color-text-button-secondary: #FFFFFF;
  }
}
```

---

## 第五步：编写 React 组件

### 5.1 创建 Button 组件

```typescript
// src/components/Button/Button.tsx

import React from 'react';
import './Button.css';

type ButtonSize = 'sm' | 'md' | 'lg';
type ButtonStyle = 'primary' | 'secondary' | 'danger';
type ButtonState = 'default' | 'hover' | 'active' | 'disabled';

interface ButtonProps {
  size?: ButtonSize;
  style?: ButtonStyle;
  state?: ButtonState;
  children: React.ReactNode;
  onClick?: () => void;
  disabled?: boolean;
  className?: string;
}

export const Button: React.FC<ButtonProps> = ({
  size = 'md',
  style = 'primary',
  state = 'default',
  children,
  onClick,
  disabled = false,
  className = ''
}) => {
  const finalState = disabled ? 'disabled' : state;
  const buttonClass = `button button--${size} button--${style} button--${finalState} ${className}`;

  return (
    <button 
      className={buttonClass} 
      onClick={onClick}
      disabled={disabled}
    >
      {children}
    </button>
  );
};
```

### 5.2 编写 CSS 样式

```css
/* src/components/Button/Button.css */

.button {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  font-size: var(--typography-button-size);
  font-weight: var(--typography-button-weight);
  line-height: var(--typography-button-line-height);
  border-radius: var(--size-button-border-radius);
  border: none;
  cursor: pointer;
  transition: all 0.2s ease-in-out;
  white-space: nowrap;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

/* Sizes */
.button--sm {
  height: var(--size-button-height-sm);
  padding: var(--size-button-padding-y-sm) var(--size-button-padding-x-sm);
}

.button--md {
  height: var(--size-button-height-md);
  padding: var(--size-button-padding-y-md) var(--size-button-padding-x-md);
}

.button--lg {
  height: var(--size-button-height-lg);
  padding: var(--size-button-padding-y-lg) var(--size-button-padding-x-lg);
}

/* Primary Button */
.button--primary.button--default {
  background-color: var(--color-button-primary-default);
  color: var(--color-text-button-primary);
}

.button--primary.button--hover {
  background-color: var(--color-button-primary-hover);
  color: var(--color-text-button-primary);
}

.button--primary.button--active {
  background-color: var(--color-button-primary-active);
  color: var(--color-text-button-primary);
}

.button--primary.button--disabled {
  background-color: var(--color-button-primary-disabled);
  color: var(--color-text-button-primary);
  cursor: not-allowed;
  opacity: 0.5;
}

.button--primary:hover:not(:disabled) {
  background-color: var(--color-button-primary-hover);
}

.button--primary:active:not(:disabled) {
  background-color: var(--color-button-primary-active);
}

/* Secondary Button */
.button--secondary.button--default {
  background-color: var(--color-button-secondary-default);
  color: var(--color-text-button-secondary);
}

.button--secondary.button--hover {
  background-color: var(--color-button-secondary-hover);
  color: var(--color-text-button-secondary);
}

.button--secondary.button--active {
  background-color: var(--color-button-secondary-active);
  color: var(--color-text-button-secondary);
}

.button--secondary.button--disabled {
  background-color: var(--color-button-secondary-default);
  color: var(--color-text-button-secondary);
  cursor: not-allowed;
  opacity: 0.5;
}

.button--secondary:hover:not(:disabled) {
  background-color: var(--color-button-secondary-hover);
}

/* Danger Button */
.button--danger.button--default {
  background-color: var(--color-button-danger-default);
  color: var(--color-text-button-primary);
}

.button--danger.button--hover {
  background-color: var(--color-button-danger-hover);
  color: var(--color-text-button-primary);
}

.button--danger.button--disabled {
  background-color: var(--color-button-danger-default);
  color: var(--color-text-button-primary);
  cursor: not-allowed;
  opacity: 0.5;
}

/* Dark Theme */
@media (prefers-color-scheme: dark) {
  .button--secondary.button--default,
  .button--secondary.button--disabled {
    background-color: var(--color-button-secondary-default);
  }
  
  .button--secondary.button--hover {
    background-color: var(--color-button-secondary-hover);
  }
}
```

### 5.3 使用示例

```typescript
// src/App.tsx

import { Button } from './components/Button/Button';

function App() {
  const handleClick = () => {
    console.log('Button clicked!');
  };

  return (
    <div className="app">
      {/* Primary Buttons */}
      <div>
        <h3>Primary Buttons</h3>
        <Button size="sm" style="primary" onClick={handleClick}>
          Small Button
        </Button>
        <Button size="md" style="primary" onClick={handleClick}>
          Medium Button
        </Button>
        <Button size="lg" style="primary" onClick={handleClick}>
          Large Button
        </Button>
        <Button size="md" style="primary" disabled>
          Disabled Button
        </Button>
      </div>

      {/* Secondary Buttons */}
      <div>
        <h3>Secondary Buttons</h3>
        <Button size="md" style="secondary">
          Secondary
        </Button>
      </div>

      {/* Danger Buttons */}
      <div>
        <h3>Danger Buttons</h3>
        <Button size="md" style="danger">
          Delete
        </Button>
      </div>
    </div>
  );
}

export default App;
```

---

## 第六步：数据库设计与同步

### 6.1 创建数据表

```sql
-- 创建 design_tokens 表
CREATE TABLE design_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    category VARCHAR(100) NOT NULL, -- button, color, sizing, typography
    type VARCHAR(50) NOT NULL, -- color, sizing, number, string
    light_value VARCHAR(500),
    dark_value VARCHAR(500),
    description TEXT,
    figma_id VARCHAR(255) UNIQUE,
    figma_file_id VARCHAR(255),
    status VARCHAR(50) DEFAULT 'active', -- active, deprecated, archived
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by VARCHAR(100),
    UNIQUE(name, category)
);

-- 创建索引
CREATE INDEX idx_tokens_category ON design_tokens(category);
CREATE INDEX idx_tokens_status ON design_tokens(status);
CREATE INDEX idx_tokens_figma_id ON design_tokens(figma_id);

-- 创建 token_versions 表（版本历史）
CREATE TABLE token_versions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    token_id UUID NOT NULL REFERENCES design_tokens(id) ON DELETE CASCADE,
    version_number INT NOT NULL,
    light_value_before VARCHAR(500),
    light_value_after VARCHAR(500),
    dark_value_before VARCHAR(500),
    dark_value_after VARCHAR(500),
    change_description TEXT,
    changed_by VARCHAR(100),
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(token_id, version_number)
);

CREATE INDEX idx_versions_token_id ON token_versions(token_id);

-- 创建 component_mapping 表（组件和 Token 的关联）
CREATE TABLE component_mapping (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    component_name VARCHAR(255) NOT NULL, -- Button, Card, Input, etc.
    component_variant VARCHAR(255), -- primary-sm, secondary-lg, etc.
    figma_component_id VARCHAR(255),
    figma_file_id VARCHAR(255),
    token_ids TEXT[] NOT NULL, -- 关联的 Token IDs
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(component_name, component_variant)
);

CREATE INDEX idx_mapping_component ON component_mapping(component_name);

-- 创建 token_usage 表（Token 使用统计）
CREATE TABLE token_usage (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    token_id UUID NOT NULL REFERENCES design_tokens(id),
    component_id UUID REFERENCES component_mapping(id),
    usage_count INT DEFAULT 1,
    last_used TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    platform VARCHAR(50), -- web, mobile, ios, android
    project VARCHAR(100),
    UNIQUE(token_id, component_id, platform)
);

CREATE INDEX idx_usage_token_id ON token_usage(token_id);
CREATE INDEX idx_usage_component_id ON token_usage(component_id);
```

### 6.2 初始化数据

```sql
-- 插入颜色 Token
INSERT INTO design_tokens (name, category, type, light_value, dark_value, description, figma_id, status, created_by)
VALUES
  ('color/button/primary/default', 'button', 'color', '#007AFF', '#0A84FF', '主要按钮默认色', 'figma-001', 'active', 'designer'),
  ('color/button/primary/hover', 'button', 'color', '#0051D5', '#147EFF', '主要按钮悬停色', 'figma-002', 'active', 'designer'),
  ('color/button/primary/active', 'button', 'color', '#004399', '#1A95FF', '主要按钮激活色', 'figma-003', 'active', 'designer'),
  ('color/button/primary/disabled', 'button', 'color', '#CCCCCC', '#555555', '主要按钮禁用色', 'figma-004', 'active', 'designer'),
  ('color/button/secondary/default', 'button', 'color', '#F2F2F7', '#3A3A3F', '次要按钮默认色', 'figma-005', 'active', 'designer'),
  ('color/button/danger/default', 'button', 'color', '#FF3B30', '#FF453A', '危险按钮默认色', 'figma-006', 'active', 'designer');

-- 插入尺寸 Token
INSERT INTO design_tokens (name, category, type, light_value, description, figma_id, status, created_by)
VALUES
  ('size/button/height/sm', 'sizing', 'sizing', '32px', '小尺寸按钮高度', 'figma-007', 'active', 'designer'),
  ('size/button/height/md', 'sizing', 'sizing', '40px', '中等尺寸按钮高度', 'figma-008', 'active', 'designer'),
  ('size/button/height/lg', 'sizing', 'sizing', '48px', '大尺寸按钮高度', 'figma-009', 'active', 'designer'),
  ('size/button/border-radius', 'sizing', 'sizing', '8px', '按钮圆角', 'figma-010', 'active', 'designer');

-- 插入字体 Token
INSERT INTO design_tokens (name, category, type, light_value, description, figma_id, status, created_by)
VALUES
  ('typography/button/size', 'typography', 'sizing', '14px', '按钮字体大小', 'figma-011', 'active', 'designer'),
  ('typography/button/weight', 'typography', 'number', '600', '按钮字体粗细', 'figma-012', 'active', 'designer');

-- 插入组件映射
INSERT INTO component_mapping (component_name, component_variant, figma_component_id, token_ids)
VALUES
  ('Button', 'primary-sm', 'comp-001', 
    ARRAY['color/button/primary/default', 'size/button/height/sm', 'typography/button/size']),
  ('Button', 'primary-md', 'comp-002',
    ARRAY['color/button/primary/default', 'size/button/height/md', 'typography/button/size']),
  ('Button', 'primary-lg', 'comp-003',
    ARRAY['color/button/primary/default', 'size/button/height/lg', 'typography/button/size']),
  ('Button', 'secondary-md', 'comp-004',
    ARRAY['color/button/secondary/default', 'size/button/height/md', 'typography/button/size']),
  ('Button', 'danger-md', 'comp-005',
    ARRAY['color/button/danger/default', 'size/button/height/md', 'typography/button/size']);

-- 插入使用统计
INSERT INTO token_usage (token_id, component_id, usage_count, platform, project)
SELECT 
  dt.id,
  cm.id,
  1,
  'web',
  'E-Commerce Platform'
FROM design_tokens dt
JOIN component_mapping cm ON dt.id = ANY(
  (SELECT string_to_array(array_to_string(token_ids, ','), ',') FROM component_mapping)::UUID[]
)
WHERE dt.category = 'button';
```

### 6.3 同步函数示例

```typescript
// src/utils/tokenSync.ts

import axios from 'axios';

interface FigmaVariable {
  id: string;
  name: string;
  resolvedType: 'COLOR' | 'FLOAT' | 'STRING' | 'BOOLEAN';
  valuesByMode: {
    [key: string]: string;
  };
}

interface DesignToken {
  name: string;
  category: string;
  type: string;
  light_value: string;
  dark_value?: string;
  figma_id: string;
}

// 从 Figma 获取变量
async function fetchFigmaVariables(
  fileId: string,
  accessToken: string
): Promise<FigmaVariable[]> {
  const response = await axios.get(
    `https://api.figma.com/v1/files/${fileId}/variables`,
    {
      headers: { 'X-FIGMA-TOKEN': accessToken }
    }
  );
  return response.data.variables;
}

// 转换 Figma 变量为数据库格式
function transformFigmaToken(figmaVar: FigmaVariable): DesignToken {
  const [category, ...rest] = figmaVar.name.split('/');
  const subCategory = rest.join('/');
  
  return {
    name: figmaVar.name,
    category: category || 'other',
    type: figmaVar.resolvedType === 'COLOR' ? 'color' : 'sizing',
    light_value: figmaVar.valuesByMode['Light'] || figmaVar.valuesByMode['light'] || '',
    dark_value: figmaVar.valuesByMode['Dark'] || figmaVar.valuesByMode['dark'],
    figma_id: figmaVar.id
  };
}

// 同步到数据库
async function syncTokensToDatabase(tokens: DesignToken[]): Promise<void> {
  try {
    const response = await axios.post('/api/tokens/sync', {
      tokens: tokens,
      timestamp: new Date().toISOString()
    });
    
    console.log('同步成功:', response.data);
  } catch (error) {
    console.error('同步失败:', error);
    throw error;
  }
}

// 完整同步流程
export async function syncAllTokens(
  figmaFileId: string,
  figmaAccessToken: string
): Promise<void> {
  console.log('开始从 Figma 同步 Token...');
  
  // 1. 获取 Figma 变量
  const figmaVariables = await fetchFigmaVariables(figmaFileId, figmaAccessToken);
  console.log(`获取 ${figmaVariables.length} 个 Figma 变量`);
  
  // 2. 转换格式
  const tokens = figmaVariables.map(transformFigmaToken);
  
  // 3. 同步到数据库
  await syncTokensToDatabase(tokens);
  
  console.log('Token 同步完成！');
}

// 使用示例
// syncAllTokens('your-figma-file-id', 'your-figma-access-token');
```

---

## 第七步：API 端点实现

### 7.1 列出所有 Token

```bash
GET /api/tokens

查询参数:
- category: button, color, sizing, typography
- status: active, deprecated, archived
- theme: light, dark, both (默认)
- page: 1
- limit: 20

响应示例:
{
  "data": [
    {
      "id": "uuid-123",
      "name": "color/button/primary/default",
      "category": "button",
      "type": "color",
      "light_value": "#007AFF",
      "dark_value": "#0A84FF",
      "figma_id": "figma-001",
      "status": "active",
      "created_at": "2026-03-01T10:00:00Z",
      "updated_at": "2026-03-02T10:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150
  }
}
```

### 7.2 获取单个 Token

```bash
GET /api/tokens/{tokenId}

响应示例:
{
  "id": "uuid-123",
  "name": "color/button/primary/default",
  "category": "button",
  "type": "color",
  "light_value": "#007AFF",
  "dark_value": "#0A84FF",
  "description": "主要按钮默认色",
  "figma_id": "figma-001",
  "status": "active",
  "versions": [
    {
      "version_number": 2,
      "light_value_before": "#0066FF",
      "light_value_after": "#007AFF",
      "changed_at": "2026-03-02T10:00:00Z",
      "changed_by": "designer"
    }
  ],
  "usage": [
    {
      "component": "Button",
      "variant": "primary-sm",
      "platform": "web",
      "last_used": "2026-03-02T15:30:00Z"
    }
  ]
}
```

### 7.3 同步 Token

```bash
POST /api/tokens/sync

请求体:
{
  "figma_file_id": "your-figma-file-id",
  "tokens": [
    {
      "name": "color/button/primary/default",
      "category": "button",
      "type": "color",
      "light_value": "#007AFF",
      "dark_value": "#0A84FF",
      "figma_id": "figma-001"
    }
  ]
}

响应示例:
{
  "success": true,
  "message": "Token 同步成功",
  "stats": {
    "inserted": 5,
    "updated": 10,
    "deleted": 0,
    "timestamp": "2026-03-02T10:00:00Z"
  }
}
```

---

## 第八步：验证检查清单

使用此清单完整验证整个系统：

### Figma 设计验证
- [ ] 创建了 3 个颜色变量集合（Light/Dark）
- [ ] 创建了 4 个尺寸变量
- [ ] 创建了 2 个字体变量
- [ ] 创建了 Button 主组件
- [ ] 为所有变体绑定了变量
- [ ] 设置了 3 种按钮样式（Primary/Secondary/Danger）
- [ ] 设置了 3 种尺寸（SM/MD/LG）
- [ ] 设置了 4 种状态（Default/Hover/Active/Disabled）
- [ ] 创建了交互原型
- [ ] 导出了 JSON Token 配置

### 代码实现验证
- [ ] React Button 组件已创建
- [ ] CSS 变量已生成
- [ ] 样式文件已编写
- [ ] 响应式设计已实现
- [ ] Dark 主题已实现
- [ ] 组件已添加到 App 中
- [ ] 组件可以成功渲染

### 数据库验证
- [ ] 创建了所有必需的表
- [ ] 初始化数据已插入
- [ ] 索引已创建
- [ ] 外键关系正确
- [ ] 查询性能正常

### 同步验证
- [ ] API 端点已实现
- [ ] 可以成功同步 Token
- [ ] 版本历史已记录
- [ ] 使用统计已更新
- [ ] 没有数据重复

### 集成验证
- [ ] Token 变更自动更新代码
- [ ] 代码变更通知设计师
- [ ] 团队成员可访问 Token 列表
- [ ] 可导出多种格式

---

## 快速命令参考

### Figma 操作
```
Alt + V          打开 Variables 面板
Cmd/Ctrl + /     打开命令菜单
Cmd/Ctrl + D     创建组件副本
Cmd/Ctrl + K     打开原型
```

### 数据库操作
```bash
# 查看所有 Token
SELECT * FROM design_tokens WHERE status = 'active';

# 查看版本历史
SELECT * FROM token_versions WHERE token_id = 'uuid-123' ORDER BY changed_at DESC;

# 统计 Token 使用
SELECT token_id, SUM(usage_count) as total_usage 
FROM token_usage 
GROUP BY token_id 
ORDER BY total_usage DESC;

# 查找未使用的 Token
SELECT * FROM design_tokens dt 
WHERE NOT EXISTS (SELECT 1 FROM token_usage WHERE token_id = dt.id);
```

---

## 预期结果

完成本场景后，您将拥有：

✅ **Figma 设计系统**
- 完整的 Button 组件库
- Light 和 Dark 主题变量
- 可交互的原型

✅ **可用的代码**
- 生产就绪的 React 按钮组件
- CSS 变量样式表
- TypeScript 类型定义

✅ **数据库系统**
- Token 管理数据库
- 版本历史追踪
- 使用统计分析

✅ **自动化流程**
- Figma 到数据库的同步机制
- API 端点供应用使用
- 团队协作工作流

---

**预计完成时间**: 2-3 小时  
**难度等级**: 中级  
**技术栈**: Figma, React, TypeScript, PostgreSQL, Node.js

开始动手实践吧！🚀
