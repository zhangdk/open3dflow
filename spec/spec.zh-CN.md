# Open3DFlow v1 规范草案

> 状态：Draft
> 文档版本：0.3.0
> 目标：定义一个开源、可扩展、实现无关的 3D 流程图文件标准

## 1. 文档定位

本文件是 Open3DFlow 的人类可读规范说明，用于指导任意实现方：

- 解析文件
- 生成文件
- 做兼容处理
- 做扩展设计
- 在不同产品之间实现互操作

本文件与以下两份 JSON Schema 配套使用：

- Core Schema: [core.schema.json](../schemas/core.schema.json)
- Package Schema: [package.schema.json](../schemas/package.schema.json)

约定：

- 本文负责解释语义、解析规则、兼容策略、扩展方式。
- JSON Schema 负责定义机器可校验的语法结构。
- 若本文与 schema 在“字段是否存在、字段名、字段类型、必填性、取值约束”上冲突，以 schema 为准。
- 若 schema 无法表达运行时语义，则以本文为准。

## 2. 目标与范围

Open3DFlow 旨在成为一个通用的 3D 流程图文档标准，用于在不同应用、平台和渲染系统之间交换、保存和渲染以下信息：

- 逻辑结构：层、节点、边、分组、注释
- 3D 场景：布局结果、位置、相机视角
- 应用归档：工作区状态、历史快照、外部资源引用
- 扩展信息：厂商扩展、自定义形状、领域自定义字段

本规范不绑定任何特定编辑器、渲染引擎、前端框架或文档容器。实现方可以使用 WebGL、Three.js、Unity、桌面应用、后端服务、文档系统或其他图形系统解析同一份文档。

## 3. 设计原则

1. 语义优先。图的业务含义优先于具体渲染细节。
2. 分层建模。逻辑结构、3D 场景、编辑器工作区状态分离。
3. 核心最小化。互操作格式尽量小，应用私有状态放入 Package。
4. 可扩展。允许厂商扩展和自定义 shape/type，而不破坏核心兼容性。
5. 可验证。核心结构必须可通过 JSON Schema 校验。
6. 可降级。未知 shape、未知 type、未知扩展不应轻易导致整文档不可用。

## 4. 术语

- `Core`: 最小交换格式，用于跨工具传递图的语义结构和可选场景。
- `Scene`: Core 中的可选 3D 场景描述。
- `Package`: 面向编辑器归档的完整封装格式。
- `Schema Version`: 文档遵循的 Open3DFlow 结构版本。
- `Strict Mode`: 严格按 JSON Schema 校验的模式。
- `Lenient Mode`: 宽松读取模式，允许读取方在保留兼容性的前提下容忍部分未知或冗余信息。

## 5. 文件格式标识

### 5.1 MIME 类型

Open3DFlow 文档的官方 MIME 类型：

- **Core 格式**：`application/vnd.open3dflow.core+json`
- **Package 格式**：`application/vnd.open3dflow.package+json`

**使用场景**：

- HTTP `Content-Type` 头
- HTML `<link>` 标签的 `type` 属性
- 文件上传表单的 `accept` 属性

**示例**：

```http
Content-Type: application/vnd.open3dflow.package+json; charset=utf-8
```

**向后兼容**：

实现方**应该**同时接受通用 MIME 类型 `application/json`，但**必须**通过 `format` 字段进一步识别。

### 5.2 文件扩展名

推荐的文件扩展名：

- **Core 格式**：`.o3df` 或 `.o3df.json`
- **Package 格式**：`.o3df` 或 `.o3df.json`

**说明**：

- `.o3df` 是简洁形式，适合最终用户
- `.o3df.json` 是明确形式，便于工具识别为 JSON 文件
- 两种扩展名在语义上等价，实现方**必须**同时支持

**不推荐**：

- `.json`（过于通用，无法区分文件类型）
- `.3dflow`（与其他 3D 格式混淆）

### 5.3 格式识别

实现方**应该**按以下优先级识别 Open3DFlow 文档：

1. **MIME 类型**（HTTP 传输时）
   - 检查 `Content-Type` 头是否为 `application/vnd.open3dflow.*+json`

2. **文件扩展名**（本地文件时）
   - 检查扩展名是否为 `.o3df` 或 `.o3df.json`

3. **内容嗅探**（前两者不可用时）
   - 解析 JSON 并检查 `format` 字段
   - 若 `format` 为 `open3dflow-core` 或 `open3dflow-package`，则为 Open3DFlow 文档

**示例代码**：

```typescript
function detectOpen3DFlow(content: string): boolean {
  try {
    const doc = JSON.parse(content);
    return doc.format === 'open3dflow-core' || doc.format === 'open3dflow-package';
  } catch {
    return false;
  }
}
```

### 5.4 魔数（Magic Number）

Open3DFlow 文档是纯 JSON 格式，**不定义**二进制魔数。

文件开头应为 JSON 的起始字符：

- `{`（U+007B）— 对象起始
- `[`（U+005B）— 数组起始（不推荐，Open3DFlow 顶层应为对象）

**UTF-8 BOM**：

实现方**应该**容忍 UTF-8 BOM（`EF BB BF`），但**不应该**在生成文档时添加 BOM。

## 6. 文档层级

Open3DFlow 定义两个正式文件格式和一个嵌套概念层：

### 6.1 Core Document

Core 是最小交换单元，用于跨工具传输图的语义结构。

Core 包含：

- 文档元信息
- 图结构
- 可选场景
- 可选扩展

Core 不包含：

- 编辑器选择状态
- 临时工具状态
- 撤销重做操作栈
- 私有缓存

### 6.2 Scene Profile

Scene 是 Core 的可选子对象，用于描述 3D 摆放和视图信息。

Scene 负责：

- 坐标系定义
- 布局算法标识
- 节点和层的空间变换
- 命名视角

如果 `scene` 缺失，读取方应根据 `document` 自动布局。

### 6.3 Package Archive

Package 是面向应用和归档的完整封装格式。

Package 可包含：

- 一个完整 Core 文档
- 工作区状态
- 历史快照
- 外部资源引用

Package 适合“完整恢复编辑现场”，但不应替代 Core 作为最小互操作格式。

## 7. 解析与校验模式

### 6.1 Strict Mode

Strict Mode 用于：

- 发布前校验
- CI 校验
- 导入前的规范性检查
- 生成器回归测试

Strict Mode 的行为：

- 必须通过对应 JSON Schema 校验
- 不允许 schema 未声明字段
- 字段类型、枚举、数值范围必须完全匹配

### 6.2 Lenient Mode

Lenient Mode 用于：

- 兼容旧版本或实验性实现
- 做尽可能多的导入恢复
- 读取带扩展字段或中间态文件

Lenient Mode 的建议行为：

- 先识别 `format`
- 尝试提取已知字段
- 忽略未知字段
- 保留原始扩展数据
- 对未知 `shapeRef`、未知 `type` 做降级

注意：

- Lenient Mode 是读取建议，不改变 JSON Schema 的严格定义。
- 若实现方提供“严格校验”功能，应始终以 schema 为准。

## 8. 通用约束

以下约束由 schema 明确定义，本文同步说明，供实现方直接参考。

### 8.1 标识符

- 所有 `id` 字段均为非空字符串。
- schema 未强制全局唯一，但实现方应在各自作用域内保证唯一。
- 推荐在以下作用域内唯一：
  - `document.layers[].id`
  - `document.nodes[].id`
  - `document.edges[].id`
  - `document.groups[].id`
  - `document.annotations[].id`
  - `node.ports[].id`（节点内唯一）
  - `scene.views[].id`

### 8.2 版本号

以下字段使用语义化版本（SemVer）格式：`major.minor.patch`

- `schemaVersion`
- `generator.version`
- `scene.layout.version`

### 8.3 时间

以下字段使用 RFC 3339 / ISO 8601 日期时间字符串：

- `createdAt`
- `updatedAt`
- `history[].createdAt`

### 8.4 命名空间键

`extensions` 对象的键必须是点分命名空间格式，例如：

- `com.example.myapp`
- `org.example.plugin`
- `com.acme.analytics`

### 8.5 命名空间引用

以下引用字段使用 `namespace/name` 格式：

- `node.shapeRef`
- `node.fallbackShapeRef`
- `scene.layout.algorithm`

示例：

- `core/box`
- `core/diamond`
- `aws/ec2`
- `core/hierarchical`

### 8.6 数值范围

- `size.x/y/z` 必须大于 0
- `style.strokeWidth` 必须大于等于 0
- `style.opacity` 必须在 `0..1`
- `camera.fov` 必须大于 0
- `camera.zoom` 必须大于 0

### 8.7 额外字段

两份 schema 的大多数对象都采用 `additionalProperties: false`。这意味着：

- 在 Strict Mode 中，未声明字段会导致校验失败。
- 在 Lenient Mode 中，读取方可以在解析器里手工宽读，但这属于实现方兼容行为，不代表该文件满足正式规范。

## 9. Core 顶层结构

Core 文件的顶层结构如下：

```json
{
  "format": "open3dflow-core",
  "schemaVersion": "1.0.0",
  "generator": {
    "name": "Example Editor",
    "version": "2.4.1"
  },
  "createdAt": "2026-03-01T00:00:00.000Z",
  "updatedAt": "2026-03-01T00:00:00.000Z",
  "document": {},
  "scene": {},
  "extensions": {}
}
```

### 9.1 Core 顶层字段

- `format`
  - 必填
  - 固定值：`open3dflow-core`
- `schemaVersion`
  - 必填
  - 文档遵循的 Open3DFlow Core 结构版本
- `generator`
  - 可选
  - 记录生成该文件的工具信息
- `createdAt`
  - 可选
  - 文档创建时间
- `updatedAt`
  - 可选
  - 文档更新时间
- `document`
  - 必填
  - 逻辑图结构
- `scene`
  - 可选
  - 3D 场景信息
- `extensions`
  - 可选
  - 顶层厂商扩展命名空间

## 10. Core Document

`document` 是标准的核心部分，包含图的语义结构。

```json
{
  "id": "arch-microservices",
  "title": "Microservices Architecture",
  "description": "A layered service topology",
  "metadata": {},
  "layers": [],
  "nodes": [],
  "edges": [],
  "groups": [],
  "annotations": [],
  "extensions": {}
}
```

### 10.1 Document 字段

- `id`
  - 可选
  - 文档稳定标识符
- `title`
  - 可选
  - 人类可读标题
- `description`
  - 可选
  - 文档描述
- `metadata`
  - 可选
  - 实现无关的业务元数据，允许任意键值
- `layers`
  - 必填
  - 逻辑层数组
- `nodes`
  - 必填
  - 节点数组
- `edges`
  - 必填
  - 边数组
- `groups`
  - 必填
  - 分组/容器数组
- `annotations`
  - 必填
  - 注释数组
- `extensions`
  - 可选
  - 文档级厂商扩展

注意：

- 即使没有分组或注释，`groups` 和 `annotations` 在 Strict Mode 中也应出现，值为 `[]`。

## 11. 核心对象模型

### 11.1 Layer

Layer 表示逻辑层级，不直接等于三维坐标。

```json
{
  "id": "services",
  "label": "Services",
  "order": 1,
  "visible": true,
  "locked": false,
  "style": {},
  "metadata": {},
  "extensions": {}
}
```

字段说明：

- `id`
  - 必填
- `label`
  - 必填
- `order`
  - 必填
  - 逻辑顺序，不等于世界坐标
- `visible`
  - 可选
  - 是否可见
- `locked`
  - 可选
  - 是否锁定
- `style`
  - 可选
  - 建议样式
- `metadata`
  - 可选
- `extensions`
  - 可选

### 11.2 Node

Node 同时表达“语义类型”和“建议外观”。

```json
{
  "id": "api-gateway",
  "type": "gateway",
  "label": "API Gateway",
  "layer": "services",
  "shapeRef": "core/diamond",
  "fallbackShapeRef": "core/box",
  "size": { "x": 2, "y": 1, "z": 1 },
  "ports": [],
  "style": {},
  "metadata": {},
  "extensions": {}
}
```

字段说明：

- `id`
  - 必填
- `type`
  - 必填
  - 语义类型
- `label`
  - 必填
- `layer`
  - 必填
  - 引用所属层 ID
- `shapeRef`
  - 必填
  - `namespace/name`
- `fallbackShapeRef`
  - 可选
  - 读取方无法识别 `shapeRef` 时的降级形状
- `size`
  - 可选
  - 三维尺寸
- `ports`
  - 可选
  - 端口数组
- `style`
  - 可选
- `metadata`
  - 可选
- `extensions`
  - 可选

#### 11.2. 推荐 Node 类型

规范不强制固定枚举，但推荐保留以下公共语义：

- `process`
- `service`
- `database`
- `queue`
- `storage`
- `decision`
- `actor`
- `gateway`
- `external`
- `note`

未知 `type` 不应导致 Lenient Mode 解析失败。

#### 11.2. Shape 降级规则

若读取方不支持某个 `shapeRef`，应按以下顺序降级：

1. 使用 `fallbackShapeRef`
2. 使用同类默认形状
3. 最终降级为 `core/box`

### 11.3 Port

Port 是节点上的连接点，是一等对象。

```json
{
  "id": "http-in",
  "label": "HTTP",
  "direction": "in",
  "side": "-x",
  "offset": { "x": 0, "y": 0, "z": 0 },
  "metadata": {},
  "extensions": {}
}
```

字段说明：

- `id`
  - 必填
- `label`
  - 可选
- `direction`
  - 必填
  - 枚举：`in`、`out`、`bidirectional`
- `side`
  - 可选
  - 枚举：`+x`、`-x`、`+y`、`-y`、`+z`、`-z`
- `offset`
  - 可选
  - 相对于节点局部坐标的偏移
- `metadata`
  - 可选
- `extensions`
  - 可选

### 11.4 Edge

Edge 表示节点或端口之间的逻辑连接。

```json
{
  "id": "edge-web-api",
  "type": "request",
  "source": {
    "node": "web-app",
    "port": "out"
  },
  "target": {
    "node": "api-gateway",
    "port": "http-in"
  },
  "label": "HTTPS",
  "directed": true,
  "style": {},
  "routing": {},
  "metadata": {},
  "extensions": {}
}
```

字段说明：

- `id`
  - 必填
- `type`
  - 可选
  - 语义类型，如 `request`、`event`、`dependency`
- `source`
  - 必填
  - `EndpointRef`
- `target`
  - 必填
  - `EndpointRef`
- `label`
  - 可选
- `directed`
  - 可选
  - 是否有方向
- `style`
  - 可选
- `routing`
  - 可选
- `metadata`
  - 可选
- `extensions`
  - 可选

#### 11.4. EndpointRef

端点对象结构：

```json
{
  "node": "api-gateway",
  "port": "http-in"
}
```

字段说明：

- `node`
  - 必填
  - 引用节点 ID
- `port`
  - 可选
  - 引用该节点下的端口 ID

#### 11.4. Routing

`routing` 是路由提示，不绑定具体渲染引擎。

```json
{
  "controlPoints": [
    { "x": 1, "y": 0, "z": 0 }
  ],
  "hint": "prefer-curved"
}
```

字段说明：

- `controlPoints`
  - 可选
  - 控制点数组
- `hint`
  - 可选
  - 路由提示字符串，由实现方约定

### 11.5 Group

Group 表示容器、子系统、边界框或聚合区域。

```json
{
  "id": "vpc-1",
  "type": "container",
  "label": "Production VPC",
  "members": ["api-gateway", "user-service"],
  "style": {},
  "metadata": {},
  "extensions": {}
}
```

字段说明：

- `id`
  - 必填
- `type`
  - 必填
  - 推荐值：`container`、`cluster`、`swimlane`
- `label`
  - 可选
- `members`
  - 必填
  - 成员 ID 数组
- `style`
  - 可选
- `metadata`
  - 可选
- `extensions`
  - 可选

说明：

- schema 不区分 `members` 是 node 还是 group；由读取方结合上下文解析。

### 11.6 Annotation

Annotation 用于注释、标题、说明文字和图例。

```json
{
  "id": "note-latency",
  "type": "note",
  "text": "Cross-region replication adds latency",
  "anchor": {
    "node": "primary-db"
  },
  "style": {},
  "metadata": {},
  "extensions": {}
}
```

字段说明：

- `id`
  - 必填
- `type`
  - 必填
- `text`
  - 必填
- `anchor`
  - 可选
  - `AnnotationAnchor`
- `style`
  - 可选
- `metadata`
  - 可选
- `extensions`
  - 可选

#### 11.6. AnnotationAnchor

锚点对象至少包含以下之一：

- `node`
- `edge`
- `group`

示例：

```json
{
  "edge": "edge-web-api"
}
```

注意：

- schema 约束为 `minProperties: 1`。
- 本版本不强制互斥；若实现方同时写入多个锚点键，应自行定义优先级。

## 12. Scene Profile

`scene` 是可选对象，用于表达 3D 摆放和视图。

```json
{
  "coordinateSystem": "right-handed-y-up",
  "unit": "world",
  "layout": {
    "algorithm": "core/hierarchical",
    "version": "1.0.0"
  },
  "nodeTransforms": {},
  "layerTransforms": {},
  "views": [],
  "extensions": {}
}
```

### 12.1 Scene 字段

- `coordinateSystem`
  - 可选
  - v1 schema 枚举仅允许：`right-handed-y-up`
- `unit`
  - 可选
  - v1 schema 枚举仅允许：`world`
- `layout`
  - 可选
  - 布局算法来源描述
- `nodeTransforms`
  - 可选
  - 节点变换映射，key 为节点 ID
- `layerTransforms`
  - 可选
  - 层变换映射，key 为层 ID
- `views`
  - 可选
  - 视角数组
- `extensions`
  - 可选

### 12.2 Transform

节点和层的空间信息统一为：

```json
{
  "position": { "x": 0, "y": 4, "z": 0 },
  "rotation": { "x": 0, "y": 0, "z": 0 },
  "scale": { "x": 1, "y": 1, "z": 1 }
}
```

字段说明：

- `position`
  - 可选
- `rotation`
  - 可选
- `scale`
  - 可选

说明：

- v1 不强制三者同时出现。
- 不支持 `rotation` 或 `scale` 的读取方可以忽略它们。

### 12.3 LayoutRef

```json
{
  "algorithm": "core/hierarchical",
  "version": "1.0.0"
}
```

字段说明：

- `algorithm`
  - 必填
  - `namespace/name`
- `version`
  - 可选
  - 布局器版本

说明：

- `layout` 是参考信息，不保证不同实现渲染结果完全一致。

### 12.4 View

View 表示一个命名相机视角。

```json
{
  "id": "default",
  "label": "Default View",
  "camera": {
    "projection": "perspective",
    "position": { "x": 10, "y": 8, "z": 12 },
    "target": { "x": 0, "y": 0, "z": 0 },
    "fov": 50
  }
}
```

字段说明：

- `id`
  - 必填
- `label`
  - 可选
- `camera`
  - 必填

### 12.5 Camera

```json
{
  "projection": "perspective",
  "position": { "x": 10, "y": 8, "z": 12 },
  "target": { "x": 0, "y": 0, "z": 0 },
  "fov": 50,
  "zoom": 1.2
}
```

字段说明：

- `projection`
  - 必填
  - 枚举：`perspective`、`orthographic`
- `position`
  - 必填
- `target`
  - 必填
- `fov`
  - 可选
  - 透视相机场景常用
- `zoom`
  - 可选
  - 正交相机场景常用

说明：

- schema 未强制 `projection=perspective` 时必须有 `fov`，也未强制 `projection=orthographic` 时必须有 `zoom`。
- 实现方可以在应用层额外加语义校验。

## 13. 样式模型

v1 仅定义“建议样式”，不定义具体渲染效果。

样式对象在 schema 中允许额外字段；因此样式是 v1 少数明确留出扩展空间的对象。

### 13.1 标准推荐字段

- `fill`
- `stroke`
- `strokeWidth`
- `opacity`
- `label`
- `materialHint`

### 13.2 非目标字段

以下内容不建议写入标准字段：

- hover 状态样式
- 选中态样式
- 动画时序细节
- 引擎专有材质参数
- 特定渲染器的内部缓存

### 13.3 样式解析建议

- 严格实现：按 schema 读取已知字段，其余仍可保留，因为 `Style.additionalProperties = true`
- 渲染器实现：可忽略不支持的样式键
- 转换器实现：尽量保留原始样式键，避免信息丢失

## 14. 扩展机制

### 14.1 顶层扩展

顶层 `extensions` 用于厂商或领域扩展，键必须使用命名空间。

示例：

```json
{
  "extensions": {
    "com.example.myapp": {},
    "com.example.analytics": {}
  }
}
```

### 14.2 对象级扩展

以下主要业务对象允许 `extensions`：

- Core 顶层
- `document`
- `layer`
- `node`
- `port`
- `edge`
- `group`
- `annotation`
- `scene`
- `workspace`
- `historyEntry`
- `asset`

注意：

- 并非 schema 中所有对象都允许 `extensions`。
- 例如 `EndpointRef`、`Routing`、`Transform`、`Camera`、`View` 在 v1 schema 中不允许额外扩展字段。

### 14.3 metadata 与 extensions 的区别

- `metadata`
  - 用于业务数据
  - 面向用户域模型
  - 不要求命名空间
- `extensions`
  - 用于厂商或规范扩展
  - 面向工具能力扩展
  - 要求命名空间键

### 14.4 扩展兼容建议

读取方应：

- 保留无法理解的 `extensions` 数据
- 不因未知扩展而拒绝整个文档
- 仅在 Strict Mode 且字段破坏 schema 时才报错

## 15. Package Archive

Package 面向完整归档，顶层结构如下：

```json
{
  "format": "open3dflow-package",
  "schemaVersion": "1.0.0",
  "generator": {
    "name": "Example Editor",
    "version": "2.4.1"
  },
  "createdAt": "2026-03-01T00:00:00.000Z",
  "updatedAt": "2026-03-01T00:00:00.000Z",
  "document": {},
  "workspace": {},
  "history": [],
  "assets": [],
  "extensions": {}
}
```

### 15.1 Package 顶层字段

- `format`
  - 必填
  - 固定值：`open3dflow-package`
- `schemaVersion`
  - 必填
- `generator`
  - 可选
- `createdAt`
  - 可选
- `updatedAt`
  - 可选
- `document`
  - 必填
  - 一个完整合法的 `open3dflow-core` 文档
- `workspace`
  - 可选
- `history`
  - 可选
- `assets`
  - 可选
- `extensions`
  - 可选

### 15.2 Workspace

`workspace` 用于存储应用工作区状态，不应进入 Core。

```json
{
  "activeViewId": "default",
  "theme": "dark",
  "editorHints": {},
  "selection": {
    "nodes": ["web-app"],
    "edges": ["edge-1"],
    "groups": []
  },
  "extensions": {}
}
```

字段说明：

- `activeViewId`
  - 可选
  - 引用 `scene.views[].id`
- `theme`
  - 可选
- `editorHints`
  - 可选
  - 允许任意键值
- `selection`
  - 可选
- `extensions`
  - 可选

#### 15.2. Selection

```json
{
  "nodes": ["web-app"],
  "edges": ["edge-1"],
  "groups": ["vpc-1"]
}
```

字段说明：

- `nodes`
  - 可选
  - 选中节点 ID 数组
- `edges`
  - 可选
  - 选中边 ID 数组
- `groups`
  - 可选
  - 选中分组 ID 数组

### 15.3 HistoryEntry

`history` 是历史快照数组。v1 中每个历史项是完整快照，不是 diff。

```json
{
  "id": "snapshot-1",
  "label": "Before refactor",
  "description": "Saved before service split",
  "createdAt": "2026-03-01T00:00:00.000Z",
  "document": {
    "format": "open3dflow-core",
    "schemaVersion": "1.0.0",
    "document": {
      "layers": [],
      "nodes": [],
      "edges": [],
      "groups": [],
      "annotations": []
    }
  },
  "extensions": {}
}
```

字段说明：

- `id`
  - 必填
- `label`
  - 可选
- `description`
  - 可选
- `createdAt`
  - 必填
- `document`
  - 必填
  - 完整 Core 文档快照
- `extensions`
  - 可选

### 15.4 Asset

`assets` 描述被 Package 引用的外部资源。

```json
{
  "id": "aws-pack",
  "kind": "shape-pack",
  "uri": "https://example.com/packs/aws.json",
  "mimeType": "application/json",
  "integrity": "sha256-...",
  "metadata": {},
  "extensions": {}
}
```

字段说明：

- `id`
  - 必填
- `kind`
  - 必填
  - 枚举：`icon`、`texture`、`font`、`shape-pack`、`other`
- `uri`
  - 必填
- `mimeType`
  - 可选
- `integrity`
  - 可选
  - 完整性校验字符串
- `metadata`
  - 可选
- `extensions`
  - 可选

## 16. 解析流程建议

以下流程适用于实现导入器、查看器或转换器。

### 16.1 解析 Core

1. 读取 JSON。
2. 检查顶层 `format` 是否为 `open3dflow-core`。
3. 在 Strict Mode 下按 [core.schema.json](../schemas/core.schema.json) 校验。
4. 解析 `document`。
5. 若存在 `scene`，解析场景；否则执行默认布局。
6. 读取并保留 `extensions`。
7. 对未知 `shapeRef`、未知 `type` 做降级。

### 16.2 解析 Package

1. 读取 JSON。
2. 检查顶层 `format` 是否为 `open3dflow-package`。
3. 在 Strict Mode 下按 [package.schema.json](../schemas/package.schema.json) 校验。
4. 解析顶层 `document`，按 Core 逻辑处理。
5. 解析 `workspace`。
6. 如需要版本浏览，解析 `history` 中的每个 `HistoryEntry.document`。
7. 解析 `assets`，但不要在解析阶段默认下载外部资源。

### 16.3 引用完整性建议

schema 目前不负责跨字段引用完整性校验。实现方建议额外检查：

- `node.layer` 必须引用存在的 layer
- `edge.source.node` / `edge.target.node` 必须引用存在的 node
- `edge.source.port` / `edge.target.port` 若存在，应引用对应节点下存在的 port
- `group.members` 应引用存在的 node 或 group
- `workspace.activeViewId` 若存在，应引用存在的 `scene.views[].id`

## 17. 生成流程建议

生成器在输出文件时建议遵循以下规则：

1. 明确选择输出 Core 还是 Package。
2. 始终写入正确的 `format` 常量。
3. 始终写入 `schemaVersion`。
4. 在 Strict Mode 导出前做一次本地 schema 校验。
5. 若输出 Core：
   - 至少写出 `document.layers`、`document.nodes`、`document.edges`、`document.groups`、`document.annotations`
6. 若输出 Package：
   - 顶层 `document` 必须是完整 Core 文档，不要只塞 `document.document`
7. 尽量保留未知 `metadata` 和 `extensions`。

## 18. 兼容与迁移规则

### 18.1 未知字段

- Strict Mode：未知字段直接视为不合法。
- Lenient Mode：可以忽略未知字段，但建议保留原始数据以便回写。

### 18.2 未知类型

- 未知 `type`：按通用对象处理。
- 未知 `shapeRef`：按 `fallbackShapeRef`、同类默认形状、`core/box` 顺序降级。
- 未知 `layout.algorithm`：忽略，仅使用已有坐标或本地布局器。

### 18.3 缺失 Scene

若 `scene` 缺失：

1. 读取 `document`
2. 按实现内默认布局算法自动生成空间位置
3. 生成一个默认视角

### 18.4 缺失可选数组

- 在 Core 中，`groups` 和 `annotations` 不是可选字段，Strict Mode 下必须存在。
- 在 Package 中，`history` 和 `assets` 可缺失。
- Lenient Mode 下，读取方可以将缺失的可选容器视为空容器，但回写时应补齐为规范结构。

### 18.5 版本兼容性承诺

#### 18.5. 版本号语义

Open3DFlow 使用语义化版本（SemVer）：`major.minor.patch`

- **主版本号（major）**：包含破坏性变更，不保证向后兼容
- **次版本号（minor）**：新增功能，保持向后兼容
- **修订号（patch）**：错误修复和文档澄清，完全向后兼容

#### 18.5. 破坏性变更定义

以下变更**必须**提升主版本号：

1. **删除必需字段**
   - 示例：删除 `node.label` 字段

2. **修改字段类型**
   - 示例：将 `layer.order` 从 `number` 改为 `string`

3. **修改字段语义**
   - 示例：将 `node.layer` 从层 ID 改为层名称

4. **收紧约束**
   - 示例：将可选字段改为必需字段
   - 示例：缩小枚举值范围

5. **修改引用规则**
   - 示例：要求 `shapeRef` 必须包含命名空间

#### 18.5. 非破坏性变更

以下变更**可以**在次版本号中进行：

1. **新增可选字段**
   - 旧版本解析器会忽略新字段（`additionalProperties: false` 除外）

2. **放宽约束**
   - 示例：将必需字段改为可选
   - 示例：扩大枚举值范围

3. **新增对象类型**
   - 示例：新增 `Connector` 对象类型

4. **弃用字段**（但不删除）
   - 使用 `deprecated` 标记，保留至少一个主版本周期

#### 18.5. 向后兼容承诺

**同一主版本内的兼容性**：

- 1.x 版本的解析器**必须**能够读取所有 1.0 到 1.x 的文档
- 1.x 版本的生成器**应该**生成 1.0 兼容的文档（除非使用新功能）

**跨主版本的兼容性**：

- 2.0 解析器**应该**尝试读取 1.x 文档（尽力而为）
- 2.0 解析器**不保证**能正确解析 1.x 文档的所有语义

#### 18.5. 版本协商机制

**解析器行为**：

1. **读取 `schemaVersion` 字段**
   ```json
   {
     "format": "open3dflow-core",
     "schemaVersion": "2.1.0"
   }
   ```

2. **版本匹配规则**：
   - 若解析器版本 = 文档版本：正常解析
   - 若解析器版本 > 文档版本（同一主版本）：正常解析（向后兼容）
   - 若解析器版本 < 文档版本（同一主版本）：尝试解析，忽略未知字段
   - 若解析器主版本 ≠ 文档主版本：警告用户，尝试降级解析

3. **错误处理**：
   ```json
   {
     "error": "VersionMismatchWarning",
     "message": "文档版本 2.0.0 高于解析器版本 1.5.0，可能无法完全解析",
     "parserVersion": "1.5.0",
     "documentVersion": "2.0.0"
   }
   ```

#### 18.5. 版本升级路径

**从 1.x 升级到 2.x**：

每个主版本升级**必须**提供：

1. **变更日志**（CHANGELOG.md）
   - 列出所有破坏性变更
   - 列出新增功能
   - 列出弃用功能

2. **迁移指南**（MIGRATION.md）
   - 提供字段映射表
   - 提供示例代码
   - 提供自动化迁移工具（如果可能）

3. **过渡期支持**
   - 新版本解析器应支持旧版本文档至少 6 个月
   - 提供"兼容模式"开关

**示例迁移指南**：

```markdown
## 从 1.x 迁移到 2.0

### 破坏性变更

1. `node.shape` 重命名为 `node.shapeRef`
   - 旧：`"shape": "box"`
   - 新：`"shapeRef": "core/box"`

2. `layer.zIndex` 重命名为 `layer.order`
   - 旧：`"zIndex": 0`
   - 新：`"order": 0`

### 自动迁移脚本

\`\`\`bash
npx open3dflow-migrate --from 1.x --to 2.0 input.json output.json
\`\`\`
```

#### 18.5. 版本检测示例

**TypeScript 实现**：

```typescript
function parseOpen3DFlow(json: string): FlowGraph {
  const doc = JSON.parse(json);

  // 检查格式
  if (doc.format !== 'open3dflow-core' && doc.format !== 'open3dflow-package') {
    throw new Error(`不支持的格式: ${doc.format}`);
  }

  // 检查版本
  const docVersion = parseVersion(doc.schemaVersion);
  const parserVersion = parseVersion('1.0.0'); // 当前解析器版本

  if (docVersion.major > parserVersion.major) {
    console.warn(`文档版本 ${doc.schemaVersion} 高于解析器版本，可能无法完全解析`);
  }

  if (docVersion.major < parserVersion.major) {
    console.info(`使用兼容模式解析旧版本文档 ${doc.schemaVersion}`);
    return parseLegacy(doc);
  }

  return parseNormal(doc);
}
```

破坏性变更必须提升主版本号。

## 19. 引用完整性

### 19.1 引用约束

Open3DFlow 文档中包含多种引用关系，实现方**必须**校验以下引用完整性：

#### 19.1. 必需引用

以下引用字段指向的对象**必须存在**，否则文档无效：

- `node.layer` → 必须引用 `document.layers[]` 中存在的层 ID
- `edge.source.node` → 必须引用 `document.nodes[]` 中存在的节点 ID
- `edge.target.node` → 必须引用 `document.nodes[]` 中存在的节点 ID
- `group.members[]` → 每个成员必须引用存在的 `node.id` 或 `group.id`
- `annotation.anchor.node` → 若存在，必须引用存在的节点 ID
- `annotation.anchor.edge` → 若存在，必须引用存在的边 ID
- `annotation.anchor.group` → 若存在，必须引用存在的分组 ID

#### 19.1. 可选引用

以下引用字段若存在，指向的对象**应该存在**，但缺失时不应导致整个文档被拒绝：

- `edge.source.port` → 应引用 `source.node` 下存在的端口 ID
- `edge.target.port` → 应引用 `target.node` 下存在的端口 ID
- `workspace.activeViewId` → 应引用 `scene.views[]` 中存在的视图 ID

**处理建议**：
- 若端口引用无效，应忽略端口字段，使用节点中心作为连接点
- 若视图引用无效，应使用第一个可用视图或生成默认视图

### 19.2 循环引用检测

#### 19.2. 禁止的循环引用

以下情况**必须**被检测并拒绝：

- **分组循环**：`group.members` 不得直接或间接包含自身
  - 示例：`G1 → G2 → G3 → G1` 是非法的
- **层循环**：虽然层之间无直接引用，但 `layer.order` 必须唯一且无冲突

**检测算法建议**：
```
function detectGroupCycle(groupId, visited = new Set()):
  if groupId in visited:
    throw Error("检测到分组循环引用")
  visited.add(groupId)
  for memberId in group.members:
    if member is Group:
      detectGroupCycle(memberId, visited)
```

#### 19.2. 允许的循环引用

以下情况是**合法的**：

- **边的自环**：`edge.source.node === edge.target.node` 是允许的（表示自循环）
- **双向边**：两条边互为反向（A→B 和 B→A）是允许的

### 19.3 引用完整性校验时机

实现方**应该**在以下时机执行引用完整性校验：

1. **解析时校验**（Strict Mode）
   - 在 JSON Schema 校验通过后立即执行
   - 任何引用错误都应导致解析失败
   - 返回明确的错误信息，指出哪个引用无效

2. **宽松校验**（Lenient Mode）
   - 记录引用错误但不拒绝文档
   - 尝试修复或忽略无效引用
   - 在日志中警告用户

3. **生成时校验**
   - 在序列化为 JSON 之前执行
   - 确保输出的文档引用完整

### 19.4 错误报告格式

引用完整性错误**应该**使用以下格式报告：

```json
{
  "error": "ReferenceIntegrityError",
  "code": "INVALID_NODE_LAYER_REF",
  "message": "节点 'node-123' 引用了不存在的层 'layer-999'",
  "path": "document.nodes[5].layer",
  "details": {
    "nodeId": "node-123",
    "invalidLayerId": "layer-999",
    "availableLayers": ["layer-1", "layer-2"]
  }
}
```

**标准错误码**：

| 错误码 | 说明 |
|--------|------|
| `INVALID_NODE_LAYER_REF` | 节点引用的层不存在 |
| `INVALID_EDGE_SOURCE_REF` | 边的 source 节点不存在 |
| `INVALID_EDGE_TARGET_REF` | 边的 target 节点不存在 |
| `INVALID_PORT_REF` | 端口引用无效 |
| `INVALID_GROUP_MEMBER_REF` | 分组成员引用无效 |
| `CIRCULAR_GROUP_REF` | 检测到分组循环引用 |
| `INVALID_VIEW_REF` | 工作区引用的视图不存在 |

### 19.5 引用修复策略

在 Lenient Mode 下，实现方**可以**尝试以下修复策略：

1. **缺失层引用**
   - 若节点引用的层不存在，创建一个默认层
   - 或将节点移动到第一个可用层

2. **缺失节点引用**
   - 若边引用的节点不存在，删除该边
   - 或创建占位节点（标记为 `type: "placeholder"`）

3. **循环引用**
   - 打破循环链中的最后一个引用
   - 或将循环中的所有分组扁平化

**注意**：修复策略可能改变文档语义，应明确告知用户。

## 20. 安全考虑

### 20.1 通用安全原则

Open3DFlow 文档是纯数据格式，**不包含可执行代码**。然而，实现方在处理文档时仍需注意以下安全风险。

### 20.2 外部资源加载

#### 20.2. URI 安全

`assets` 数组中的 `uri` 字段可能指向外部资源，实现方**必须**：

1. **验证 URI 协议**
   - 仅允许 `https://`、`http://`、`data:` 协议
   - 禁止 `file://`、`javascript:`、`vbscript:` 等危险协议

2. **防止 SSRF 攻击**
   - 不应自动加载外部资源
   - 加载前应征得用户同意
   - 禁止访问内网地址（`127.0.0.1`、`10.0.0.0/8`、`192.168.0.0/16` 等）

3. **验证完整性**
   - 若提供 `integrity` 字段（如 `sha256-...`），**必须**验证资源哈希
   - 若哈希不匹配，**必须**拒绝加载

**示例**：
```json
{
  "id": "aws-icons",
  "kind": "shape-pack",
  "uri": "https://cdn.example.com/shapes/aws.json",
  "integrity": "sha256-abc123...",
  "mimeType": "application/json"
}
```

#### 20.2. MIME 类型验证

加载外部资源时，**应该**验证 HTTP 响应的 `Content-Type` 与 `mimeType` 字段一致，防止内容类型混淆攻击。

### 20.3 扩展数据安全

#### 20.3. 扩展沙箱

`extensions` 字段可以包含任意 JSON 数据，实现方**必须**：

1. **不执行扩展代码**
   - 即使扩展数据看起来像代码（如包含 JavaScript 字符串），也不应执行
   - 扩展数据应被视为纯数据

2. **限制扩展大小**
   - 单个扩展对象不应超过 1MB
   - 总扩展数据不应超过文档大小的 50%

3. **防止原型污染**
   - 解析 JSON 时使用 `JSON.parse()`，不使用 `eval()`
   - 避免将扩展数据直接合并到原型链

#### 20.3. XSS 防护

若实现方在 Web 环境中渲染文档，**必须**：

1. **转义用户输入**
   - `node.label`、`edge.label`、`layer.label` 等文本字段可能包含 HTML 标签
   - 渲染前必须进行 HTML 转义或使用 `textContent` 而非 `innerHTML`

2. **清理 SVG 内容**
   - 若 `shapeRef` 指向自定义 SVG，必须清理其中的 `<script>` 标签和事件处理器

### 20.4 拒绝服务（DoS）防护

#### 20.4. 文件大小限制

实现方**应该**限制文档大小，防止内存耗尽：

- **Core 文档**：建议不超过 10MB
- **Package 文档**：建议不超过 50MB（包含历史快照）
- **单个历史快照**：建议不超过 10MB

#### 20.4. 复杂度限制

实现方**应该**限制文档复杂度：

- **节点数**：建议不超过 10,000 个
- **边数**：建议不超过 50,000 条
- **嵌套深度**：分组嵌套不超过 10 层
- **历史快照数**：建议不超过 100 个

超过限制时，应拒绝解析或警告用户。

#### 20.4. 解析超时

实现方**应该**为解析操作设置超时（建议 30 秒），防止恶意构造的文档导致无限循环。

### 20.5 隐私保护

#### 20.5. 敏感信息泄露

文档中的以下字段可能包含敏感信息：

- `metadata`：可能包含作者、组织、项目名称等
- `node.label`：可能包含服务器地址、数据库名称等
- `generator.name`：暴露使用的工具

**建议**：
- 导出文档前，提供"匿名化"选项，移除敏感元数据
- 不应在 `metadata` 中存储密码、API 密钥等凭证

#### 20.5. 位置信息

虽然 Open3DFlow 不是地理信息格式，但 3D 坐标可能间接暴露物理布局信息（如数据中心机架位置）。

**建议**：
- 若文档包含敏感位置信息，应使用加密传输（HTTPS）
- 考虑提供坐标混淆选项

### 20.6 传输安全

Open3DFlow 文档**不提供**内置的加密或签名机制。若需要保护文档的机密性和完整性，**必须**使用传输层安全措施：

- **机密性**：使用 HTTPS/TLS 传输
- **完整性**：使用 HTTPS/TLS 或独立的数字签名（如 JWS）
- **认证**：使用 OAuth 2.0、API 密钥等机制控制访问

### 20.7 安全检查清单

实现方在发布前**应该**完成以下安全检查：

- [ ] 禁止执行扩展数据中的代码
- [ ] 验证所有外部 URI 的协议和完整性
- [ ] 对用户输入的文本进行 HTML 转义
- [ ] 限制文档大小和复杂度
- [ ] 设置解析超时
- [ ] 防止 SSRF 攻击（禁止访问内网地址）
- [ ] 使用 HTTPS 传输敏感文档
- [ ] 提供匿名化导出选项

## 21. 性能指导

### 21.1 文档大小建议

**推荐限制**：

| 格式 | 文件大小 | 节点数 | 边数 | 说明 |
|------|---------|--------|------|------|
| Core | ≤ 10 MB | ≤ 10,000 | ≤ 50,000 | 跨工具交换格式 |
| Package | ≤ 50 MB | ≤ 10,000 | ≤ 50,000 | 编辑器归档格式 |

**超出限制的处理**：

- 实现方**应该**在解析前检查文件大小
- 实现方**可以**拒绝解析超大文档，并返回明确错误信息
- 实现方**可以**提供"大文档模式"（流式解析、延迟加载、LOD 渲染）

### 21.2 解析性能

**时间复杂度要求**：

- 引用完整性验证：O(n)，其中 n 为节点+边+层+组+注释总数
- 循环引用检测：O(n)，使用拓扑排序或 DFS
- JSON Schema 校验：O(n)

**推荐实现策略**：

1. **流式解析**：使用 SAX/streaming JSON parser 处理大文档
2. **延迟验证**：先解析结构，后台异步验证引用完整性
3. **增量渲染**：优先渲染可见区域，延迟加载屏幕外节点
4. **索引构建**：解析时构建 `id → object` 映射表，加速引用查找

**示例（JavaScript）**：

```javascript
// 构建索引加速引用查找
function buildIndex(doc) {
  const index = {
    layers: new Map(),
    nodes: new Map(),
    edges: new Map(),
    groups: new Map()
  };

  doc.document.layers.forEach(layer => index.layers.set(layer.id, layer));
  doc.document.nodes.forEach(node => index.nodes.set(node.id, node));
  doc.document.edges.forEach(edge => index.edges.set(edge.id, edge));
  doc.document.groups?.forEach(group => index.groups.set(group.id, group));

  return index;
}

// O(1) 引用查找
function validateNodeLayerRef(node, index) {
  if (!index.layers.has(node.layer)) {
    throw new Error(`INVALID_NODE_LAYER_REF: node ${node.id} references non-existent layer ${node.layer}`);
  }
}
```

### 21.3 渲染性能

**3D 场景优化**：

1. **视锥裁剪**（Frustum Culling）：只渲染相机视野内的节点
2. **LOD**（Level of Detail）：远距离节点使用简化几何体
3. **实例化渲染**（Instanced Rendering）：相同形状的节点批量渲染
4. **遮挡剔除**（Occlusion Culling）：跳过被遮挡的节点

**文字渲染优化**：

- 距离阈值：相机距离 > 25 单位时隐藏文字标签
- SDF 字体：使用 Signed Distance Field 技术渲染清晰文字
- Billboard 模式：文字始终面向相机，减少重绘

**边渲染优化**：

- 贝塞尔曲线细分：根据相机距离动态调整曲线段数
- 跨层边批处理：相同样式的边合并为单次绘制调用

### 21.4 内存管理

**推荐策略**：

1. **对象池**：复用几何体和材质对象
2. **纹理压缩**：使用 WebP/AVIF 格式存储资源
3. **垃圾回收**：及时释放不再使用的 3D 对象（调用 `dispose()`）
4. **弱引用**：缓存使用 WeakMap 避免内存泄漏

**内存预算**（浏览器环境）**：

| 文档规模 | 内存占用 | 说明 |
|---------|---------|------|
| 100 节点 | ≤ 50 MB | 移动端目标 |
| 1,000 节点 | ≤ 200 MB | 桌面端目标 |
| 10,000 节点 | ≤ 1 GB | 大文档模式 |

### 21.5 网络传输优化

**压缩**：

- 使用 gzip 或 Brotli 压缩 JSON（通常可减少 70~80% 体积）
- HTTP 响应头：`Content-Encoding: br`

**分块加载**：

- Package 格式支持外部资源引用（`assets[].uri`）
- 核心文档先加载，资源按需加载

**缓存策略**：

- Core 文档：`Cache-Control: public, max-age=31536000, immutable`（内容寻址）
- Package 文档：`Cache-Control: private, max-age=3600`（用户私有）

## 22. 错误处理

### 22.1 错误分类

Open3DFlow 实现方**应该**区分以下错误类型：

| 错误类型 | 严重性 | 处理策略 |
|---------|--------|---------|
| **语法错误** | 致命 | 拒绝解析，返回错误信息 |
| **引用完整性错误** | 致命 | 拒绝解析，返回错误信息 |
| **安全错误** | 致命 | 拒绝解析，记录安全日志 |
| **未知字段** | 警告 | 忽略字段，继续解析 |
| **未知 shapeRef** | 警告 | 使用 fallbackShapeRef |
| **未知 type** | 警告 | 使用默认 type |
| **缺失可选字段** | 信息 | 使用默认值 |

### 22.2 错误码规范

实现方**应该**使用以下错误码：

**语法错误（1xxx）**：

- `1001 INVALID_JSON`：JSON 语法错误
- `1002 INVALID_SCHEMA`：不符合 JSON Schema
- `1003 MISSING_REQUIRED_FIELD`：缺少必填字段
- `1004 INVALID_FIELD_TYPE`：字段类型错误

**引用完整性错误（2xxx）**：

- `2001 INVALID_NODE_LAYER_REF`：节点引用不存在的层
- `2002 INVALID_EDGE_SOURCE_REF`：边引用不存在的源节点
- `2003 INVALID_EDGE_TARGET_REF`：边引用不存在的目标节点
- `2004 INVALID_GROUP_MEMBER_REF`：组引用不存在的成员
- `2005 CIRCULAR_GROUP_REF`：组成员循环引用
- `2006 INVALID_ANNOTATION_TARGET_REF`：注释引用不存在的目标

**安全错误（3xxx）**：

- `3001 UNSAFE_URI_SCHEME`：不安全的 URI 协议
- `3002 SSRF_RISK`：SSRF 攻击风险（内网地址）
- `3003 XSS_RISK`：XSS 攻击风险（未转义的 HTML）
- `3004 DOCUMENT_TOO_LARGE`：文档超过大小限制
- `3005 TOO_MANY_NODES`：节点数超过限制
- `3006 TOO_MANY_EDGES`：边数超过限制
- `3007 PARSE_TIMEOUT`：解析超时

**兼容性警告（4xxx）**：

- `4001 UNKNOWN_FIELD`：未知字段（已忽略）
- `4002 UNKNOWN_SHAPE_REF`：未知形状引用（使用 fallback）
- `4003 UNKNOWN_NODE_TYPE`：未知节点类型（使用默认值）
- `4004 UNSUPPORTED_SCHEMA_VERSION`：不支持的 schema 版本

### 22.3 错误响应格式

实现方**应该**返回结构化错误信息：

```json
{
  "success": false,
  "errors": [
    {
      "code": "2001",
      "type": "INVALID_NODE_LAYER_REF",
      "message": "Node 'node-1' references non-existent layer 'layer-999'",
      "path": "document.nodes[0].layer",
      "severity": "error"
    }
  ],
  "warnings": [
    {
      "code": "4002",
      "type": "UNKNOWN_SHAPE_REF",
      "message": "Unknown shapeRef 'custom/rocket', using fallback 'core/box'",
      "path": "document.nodes[5].shapeRef",
      "severity": "warning"
    }
  ]
}
```

**字段说明**：

- `code`：错误码（字符串，便于匹配）
- `type`：错误类型（枚举值）
- `message`：人类可读的错误描述
- `path`：JSON Path 定位错误位置
- `severity`：严重性（`error` | `warning` | `info`）

### 22.4 宽松模式（Lenient Mode）

实现方**可以**提供宽松解析模式：

- 忽略未知字段（而非报错）
- 自动修复引用错误（删除无效边、使用默认层）
- 降级渲染（未知形状使用 fallback）

**示例配置**：

```javascript
const parser = new Open3DFlowParser({
  mode: 'lenient',
  onWarning: (warning) => console.warn(warning),
  fallbackShapeRef: 'core/box',
  autoFixReferences: true
});
```

### 22.5 错误恢复策略

**引用错误恢复**：

- 节点引用不存在的层 → 移动到默认层（`layer.order = 0`）
- 边引用不存在的节点 → 删除该边
- 组引用不存在的成员 → 从组中移除该成员

**形状错误恢复**：

- 未知 `shapeRef` → 使用 `fallbackShapeRef`
- 缺失 `fallbackShapeRef` → 使用 `core/box`

**场景错误恢复**：

- 缺失 `scene` → 使用自动布局算法生成坐标
- 无效坐标（NaN/Infinity） → 使用 `(0, 0, 0)`

## 23. 扩展实现建议

### 23.1 自定义节点类型

建议：

- 使用已有公共 `type` 之一，或定义自有类型
- 若定义自有类型，仍提供可被通用查看器理解的 `shapeRef`

### 23.2 自定义形状包

建议：

- 使用命名空间化 `shapeRef`
- 在 Package 的 `assets` 中声明 `shape-pack`
- 在读取方找不到 shape pack 时使用 `fallbackShapeRef`

#### 形状包格式示例

```json
{
  "format": "shape-pack",
  "version": "1.0.0",
  "namespace": "com.example.shapes",
  "shapes": [
    {
      "id": "com.example.shapes/custom-icon",
      "label": "Custom Icon",
      "icon": "https://cdn.example.com/icons/custom.svg",
      "geometry": "box",
      "defaultSize": {"x": 2, "y": 2, "z": 0.5}
    }
  ]
}
```

#### 引用形状包

```json
{
  "format": "open3dflow-package",
  "document": {
    "nodes": [
      {
        "id": "node-1",
        "shapeRef": "com.example.shapes/custom-icon",
        "fallbackShapeRef": "core/box"
      }
    ]
  },
  "assets": [
    {
      "id": "custom-shapes",
      "kind": "shape-pack",
      "uri": "https://cdn.example.com/shapes/v1.0.0.json",
      "integrity": "sha256-abc123..."
    }
  ]
}
```

### 23.3 图片和纹理资源

#### 资源引用策略

**推荐优先级**：

1. **外部 HTTPS URL**（推荐）— CDN 缓存、独立管理
2. **Data URI**（自包含文档）— 单文件分发，但体积大
3. **相对路径**（ZIP 容器）— 未来扩展

#### 外部资源示例

```json
{
  "format": "open3dflow-package",
  "document": {
    "nodes": [
      {
        "id": "node-1",
        "shapeRef": "core/box",
        "style": {
          "texture": "asset:company-logo"
        }
      }
    ]
  },
  "assets": [
    {
      "id": "company-logo",
      "kind": "texture",
      "uri": "https://cdn.example.com/textures/logo.png",
      "mimeType": "image/png",
      "integrity": "sha256-def456..."
    }
  ]
}
```

#### Data URI 内嵌示例

```json
{
  "assets": [
    {
      "id": "small-icon",
      "kind": "icon",
      "uri": "data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciPjwvc3ZnPg==",
      "mimeType": "image/svg+xml"
    }
  ]
}
```

#### 图片格式建议

| 格式 | 适用场景 | 优势 | 劣势 |
|------|---------|------|------|
| **SVG** | 图标、简单图形 | 矢量、可缩放、体积小 | 复杂图形性能差 |
| **PNG** | 透明背景图片 | 无损、支持透明 | 体积较大 |
| **WebP** | 照片、复杂图形 | 体积小（比 PNG 小 30%） | 旧浏览器不支持 |
| **JPEG** | 照片 | 体积小 | 有损、不支持透明 |

#### 资源大小限制

**推荐限制**：

- 单个图片：≤ 2 MB
- 单个形状包：≤ 5 MB
- 所有资源总和：≤ 20 MB（Package 格式）

**超出限制的处理**：

- 实现方**应该**在加载前检查资源大小
- 实现方**可以**拒绝加载超大资源，并使用 fallback

#### 安全考虑

**允许的 URI 协议**：

- `https://`（推荐）
- `http://`（仅开发环境）
- `data:`（内嵌资源）

**禁止的 URI 协议**：

- `file://`（本地文件访问）
- `javascript:`（XSS 风险）
- `ftp://`（不安全）

**SSRF 防护**：

实现方**必须**拒绝以下目标地址：

- 内网地址（10.0.0.0/8、172.16.0.0/12、192.168.0.0/16）
- 本地回环（127.0.0.0/8、::1）
- 链路本地地址（169.254.0.0/16、fe80::/10）
- 云元数据服务（169.254.169.254）

#### 完整性验证

使用 Subresource Integrity (SRI) 验证资源：

```json
{
  "assets": [
    {
      "id": "logo",
      "uri": "https://cdn.example.com/logo.png",
      "integrity": "sha256-abc123def456...",
      "mimeType": "image/png"
    }
  ]
}
```

**验证流程**：

1. 下载资源
2. 计算 SHA-256 哈希
3. 与 `integrity` 字段比对
4. 不匹配则拒绝加载

### 23.4 领域扩展

例如：

- 云架构标签
- 运行时指标
- 成本属性
- 监控告警属性

建议放入：

- 业务语义：`metadata`
- 工具能力扩展：`extensions`

## 24. 最小示例

以下示例是一个合法的 Core 结构：

```json
{
  "format": "open3dflow-core",
  "schemaVersion": "1.0.0",
  "generator": {
    "name": "Example Editor",
    "version": "1.0.0"
  },
  "document": {
    "id": "sample-1",
    "title": "Simple Service Flow",
    "layers": [
      { "id": "frontend", "label": "Frontend", "order": 0 },
      { "id": "services", "label": "Services", "order": 1 }
    ],
    "nodes": [
      {
        "id": "web-app",
        "type": "service",
        "label": "Web App",
        "layer": "frontend",
        "shapeRef": "core/box",
        "size": { "x": 2, "y": 1, "z": 1 }
      },
      {
        "id": "api-gateway",
        "type": "gateway",
        "label": "API Gateway",
        "layer": "services",
        "shapeRef": "core/diamond",
        "size": { "x": 2, "y": 1, "z": 1 },
        "ports": [
          { "id": "http-in", "direction": "in", "side": "-x" },
          { "id": "out", "direction": "out", "side": "+x" }
        ]
      }
    ],
    "edges": [
      {
        "id": "edge-1",
        "type": "request",
        "source": { "node": "web-app" },
        "target": { "node": "api-gateway", "port": "http-in" },
        "label": "HTTPS",
        "directed": true
      }
    ],
    "groups": [],
    "annotations": []
  },
  "scene": {
    "coordinateSystem": "right-handed-y-up",
    "unit": "world",
    "layout": {
      "algorithm": "core/hierarchical",
      "version": "1.0.0"
    },
    "nodeTransforms": {
      "web-app": {
        "position": { "x": 0, "y": 0, "z": 0 }
      },
      "api-gateway": {
        "position": { "x": 4, "y": 4, "z": 0 }
      }
    },
    "layerTransforms": {
      "frontend": {
        "position": { "x": 0, "y": 0, "z": 0 }
      },
      "services": {
        "position": { "x": 0, "y": 4, "z": 0 }
      }
    },
    "views": [
      {
        "id": "default",
        "label": "Default View",
        "camera": {
          "projection": "perspective",
          "position": { "x": 10, "y": 8, "z": 12 },
          "target": { "x": 0, "y": 0, "z": 0 },
          "fov": 50
        }
      }
    ]
  }
}
```

## 25. 典型应用场景

Open3DFlow 设计为开放文档协议，可被不同类型的应用直接消费或间接承载，例如：

- 独立的 3D 流程图编辑器和查看器
- 架构设计工具
- 文档系统中的嵌入式交互图
- 白板、知识库、协作平台中的图组件
- 导出到静态文档或其他容器格式的图数据载体

实现方式示例：

- 浏览器应用直接读取 JSON 并渲染
- 桌面应用读取 JSON 并提供编辑能力
- 服务端将 JSON 转换为图片、HTML 或其他中间格式
- PDF、演示文档或知识库条目将 Open3DFlow 文档作为嵌入数据或关联资源保存

说明：

- Open3DFlow 本身定义的是图文档协议，不定义具体容器协议。
- 若某个容器格式（如 PDF、ZIP、数据库记录、富文本块）承载 Open3DFlow 数据，容器层封装不属于本规范范围。

## 26. 非目标

v1 草案暂不强制定义：

- 实时协作协议
- 二进制封装格式
- 动画时间线
- 运行时交互状态
- 权限与访问控制

这些内容可在后续规范或扩展中补充。

## 27. 建议的实现路线

对任何希望实现 Open3DFlow 的应用，建议按以下顺序工作：

1. 先实现 Core 的读取、校验和渲染。
2. 再实现 Scene 的坐标与视角恢复。
3. 如需完整归档，再实现 Package 的 `workspace`、`history`、`assets`。
4. 增加跨字段引用完整性校验。
5. 建立兼容性测试，验证不同实现之间的读写一致性。
