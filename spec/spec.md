# Open3DFlow v1 Specification Draft

> Status: Draft
> Document Version: 0.3.0
> Goal: Define an open-source, extensible, implementation-agnostic 3D flowchart file standard

## 1. Document Positioning

This document is the human-readable specification for Open3DFlow, designed to guide any implementer in:

- Parsing files
- Generating files
- Handling compatibility
- Designing extensions
- Achieving interoperability between different products

This document is used in conjunction with the following two JSON Schemas:

- Core Schema: [core.schema.json](../schemas/core.schema.json)
- Package Schema: [package.schema.json](../schemas/package.schema.json)

Conventions:

- This document is responsible for explaining semantics, parsing rules, compatibility strategies, and extension methods.
- JSON Schema is responsible for defining machine-verifiable syntax structures.
- If this document conflicts with the schema regarding "field existence, field names, field types, required status, value constraints", the schema takes precedence.
- If the schema cannot express runtime semantics, this document takes precedence.

## 2. Goals and Scope

Open3DFlow aims to become a universal 3D flowchart document standard for exchanging, saving, and rendering the following information across different applications, platforms, and rendering systems:

- Logical structure: layers, nodes, edges, groups, annotations
- 3D scene: layout results, positions, camera viewpoints
- Application archives: workspace state, history snapshots, external resource references
- Extension information: vendor extensions, custom shapes, domain-specific fields

This specification is not bound to any specific editor, rendering engine, frontend framework, or document container. Implementers can parse the same document using WebGL, Three.js, Unity, desktop applications, backend services, document systems, or other graphics systems.

## 3. Design Principles

1. Semantics first. The business meaning of the graph takes priority over specific rendering details.
2. Layered modeling. Logical structure, 3D scene, and editor workspace state are separated.
3. Minimal core. The interoperability format should be as small as possible, with application-private state placed in Package.
4. Extensible. Allow vendor extensions and custom shape/type without breaking core compatibility.
5. Verifiable. Core structure must be verifiable through JSON Schema.
6. Degradable. Unknown shapes, unknown types, and unknown extensions should not easily render the entire document unusable.

## 4. Terminology

- `Core`: Minimal exchange format for passing graph semantic structure and optional scene across tools.
- `Scene`: Optional 3D scene description in Core.
- `Package`: Complete packaging format for editor archiving.
- `Schema Version`: The Open3DFlow structure version that the document follows.
- `Strict Mode`: Mode that strictly validates according to JSON Schema.
- `Lenient Mode`: Lenient reading mode that allows readers to tolerate some unknown or redundant information while maintaining compatibility.

## 5. File Format Identification

### 5.1 MIME Types

Official MIME types for Open3DFlow documents:

- **Core format**: `application/vnd.open3dflow.core+json`
- **Package format**: `application/vnd.open3dflow.package+json`

**Use cases**:

- HTTP `Content-Type` header
- `type` attribute of HTML `<link>` tag
- `accept` attribute of file upload forms

**Example**:

```http
Content-Type: application/vnd.open3dflow.package+json; charset=utf-8
```

**Backward compatibility**:

Implementers **SHOULD** also accept the generic MIME type `application/json`, but **MUST** further identify through the `format` field.

### 5.2 File Extensions

Recommended file extensions:

- **Core format**: `.o3df` or `.o3df.json`
- **Package format**: `.o3df` or `.o3df.json`

**Description**:

- `.o3df` is the concise form, suitable for end users
- `.o3df.json` is the explicit form, making it easier for tools to recognize as JSON files
- Both extensions are semantically equivalent, and implementers **MUST** support both

**Not recommended**:

- `.json` (too generic, cannot distinguish file type)
- `.3dflow` (confusing with other 3D formats)

### 5.3 Format Recognition

Implementers **SHOULD** recognize Open3DFlow documents in the following priority order:

1. **MIME type** (during HTTP transmission)
   - Check if the `Content-Type` header is `application/vnd.open3dflow.*+json`

2. **File extension** (for local files)
   - Check if the extension is `.o3df` or `.o3df.json`

3. **Content sniffing** (when the first two are unavailable)
   - Parse JSON and check the `format` field
   - If `format` is `open3dflow-core` or `open3dflow-package`, it is an Open3DFlow document

**Example code**:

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

### 5.4 Magic Number

Open3DFlow documents are in pure JSON format and **do not define** a binary magic number.

The file should start with JSON's starting character:

- `{` (U+007B) — object start
- `[` (U+005B) — array start (not recommended, Open3DFlow top level should be an object)

**UTF-8 BOM**:

Implementers **SHOULD** tolerate UTF-8 BOM (`EF BB BF`), but **SHOULD NOT** add BOM when generating documents.

## 6. Document Hierarchy

Open3DFlow defines two official file formats and one nested conceptual layer:

### 6.1 Core Document

Core is the minimal exchange unit for transmitting graph semantic structure across tools.

Core contains:

- Document metadata
- Graph structure
- Optional scene
- Optional extensions

Core does not contain:

- Editor selection state
- Temporary tool state
- Undo/redo operation stack
- Private cache

### 6.2 Scene Profile

Scene is an optional sub-object of Core, used to describe 3D placement and view information.

Scene is responsible for:

- Coordinate system definition
- Layout algorithm identification
- Spatial transformations of nodes and layers
- Named viewpoints

If `scene` is missing, readers should automatically layout based on `document`.

### 6.3 Package Archive

Package is a complete packaging format for applications and archiving.

Package can contain:

- A complete Core document
- Workspace state
- History snapshots
- External resource references

Package is suitable for "complete restoration of editing scene", but should not replace Core as the minimal interoperability format.

## 7. Parsing and Validation Modes

### 7.1 Strict Mode

Strict Mode is used for:

- Pre-release validation
- CI validation
- Conformance checking before import
- Generator regression testing

Strict Mode behavior:

- Must pass corresponding JSON Schema validation
- Does not allow fields not declared in schema
- Field types, enums, and numeric ranges must match exactly

### 7.2 Lenient Mode

Lenient Mode is used for:

- Compatibility with old versions or experimental implementations
- Maximum import recovery
- Reading files with extension fields or intermediate states

Lenient Mode recommended behavior:

- First identify `format`
- Try to extract known fields
- Ignore unknown fields
- Preserve original extension data
- Degrade unknown `shapeRef` and unknown `type`

Note:

- Lenient Mode is a reading recommendation and does not change the strict definition of JSON Schema.
- If implementers provide "strict validation" functionality, they should always follow the schema.

## 8. General Constraints

The following constraints are explicitly defined by the schema and are explained here for direct reference by implementers.

### 8.1 Identifiers

- All `id` fields are non-empty strings.
- The schema does not enforce global uniqueness, but implementers should ensure uniqueness within their respective scopes.
- Recommended to be unique within the following scopes:
  - `document.layers[].id`
  - `document.nodes[].id`
  - `document.edges[].id`
  - `document.groups[].id`
  - `document.annotations[].id`
  - `node.ports[].id` (unique within node)
  - `scene.views[].id`

### 8.2 Version Numbers

The following fields use Semantic Versioning (SemVer) format: `major.minor.patch`

- `schemaVersion`
- `generator.version`
- `scene.layout.version`

### 8.3 Time

The following fields use RFC 3339 / ISO 8601 datetime strings:

- `createdAt`
- `updatedAt`
- `history[].createdAt`

### 8.4 Namespace Keys

Keys in the `extensions` object must be in dot-separated namespace format, for example:

- `com.example.myapp`
- `org.example.plugin`
- `com.acme.analytics`

### 8.5 Namespace References

The following reference fields use `namespace/name` format:

- `node.shapeRef`
- `node.fallbackShapeRef`
- `scene.layout.algorithm`

Examples:

- `core/box`
- `core/diamond`
- `aws/ec2`
- `core/hierarchical`

### 8.6 Numeric Ranges

- `size.x/y/z` must be greater than 0
- `style.strokeWidth` must be greater than or equal to 0
- `style.opacity` must be in `0..1`
- `camera.fov` must be greater than 0
- `camera.zoom` must be greater than 0

### 8.7 Additional Fields

Most objects in both schemas use `additionalProperties: false`. This means:

- In Strict Mode, undeclared fields will cause validation failure.
- In Lenient Mode, readers can manually read leniently in the parser, but this is implementer compatibility behavior and does not mean the file meets the official specification.

## 9. Core Top-Level Structure

The top-level structure of a Core file is as follows:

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

### 9.1 Core Top-Level Fields

- `format`
  - Required
  - Fixed value: `open3dflow-core`
- `schemaVersion`
  - Required
  - The Open3DFlow Core structure version that the document follows
- `generator`
  - Optional
  - Records information about the tool that generated this file
- `createdAt`
  - Optional
  - Document creation time
- `updatedAt`
  - Optional
  - Document update time
- `document`
  - Required
  - Logical graph structure
- `scene`
  - Optional
  - 3D scene information
- `extensions`
  - Optional
  - Top-level vendor extension namespace

## 10. Core Document

`document` is the core part of the standard, containing the semantic structure of the graph.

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

### 10.1 Document Fields

- `id`
  - Optional
  - Stable document identifier
- `title`
  - Optional
  - Human-readable title
- `description`
  - Optional
  - Document description
- `metadata`
  - Optional
  - Implementation-agnostic business metadata, allows arbitrary key-value pairs
- `layers`
  - Required
  - Array of logical layers
- `nodes`
  - Required
  - Array of nodes
- `edges`
  - Required
  - Array of edges
- `groups`
  - Required
  - Array of groups/containers
- `annotations`
  - Required
  - Array of annotations
- `extensions`
  - Optional
  - Document-level vendor extensions

Note:

- Even if there are no groups or annotations, `groups` and `annotations` should appear in Strict Mode with a value of `[]`.

## 11. Core Object Model

### 11.1 Layer

Layer represents a logical level, not directly equivalent to three-dimensional coordinates.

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

Field descriptions:

- `id`
  - Required
- `label`
  - Required
- `order`
  - Required
  - Logical order, not equivalent to world coordinates
- `visible`
  - Optional
  - Whether visible
- `locked`
  - Optional
  - Whether locked
- `style`
  - Optional
  - Suggested style
- `metadata`
  - Optional
- `extensions`
  - Optional

### 11.2 Node

Node expresses both "semantic type" and "suggested appearance".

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

Field descriptions:

- `id`
  - Required
- `type`
  - Required
  - Semantic type
- `label`
  - Required
- `layer`
  - Required
  - References the ID of the layer it belongs to
- `shapeRef`
  - Required
  - `namespace/name`
- `fallbackShapeRef`
  - Optional
  - Fallback shape when the reader cannot recognize `shapeRef`
- `size`
  - Optional
  - Three-dimensional size
- `ports`
  - Optional
  - Array of ports
- `style`
  - Optional
- `metadata`
  - Optional
- `extensions`
  - Optional

#### 11.2.1 Recommended Node Types

The specification does not enforce a fixed enumeration, but recommends preserving the following common semantics:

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

Unknown `type` should not cause Lenient Mode parsing to fail.

#### 11.2.2 Shape Degradation Rules

If the reader does not support a certain `shapeRef`, it should degrade in the following order:

1. Use `fallbackShapeRef`
2. Use the default shape of the same category
3. Finally degrade to `core/box`

### 11.3 Port

Port is a connection point on a node and is a first-class object.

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

Field descriptions:

- `id`
  - Required
- `label`
  - Optional
- `direction`
  - Required
  - Enum: `in`, `out`, `bidirectional`
- `side`
  - Optional
  - Enum: `+x`, `-x`, `+y`, `-y`, `+z`, `-z`
- `offset`
  - Optional
  - Offset relative to the node's local coordinates
- `metadata`
  - Optional
- `extensions`
  - Optional

### 11.4 Edge

Edge represents a logical connection between nodes or ports.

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

Field descriptions:

- `id`
  - Required
- `type`
  - Optional
  - Semantic type, such as `request`, `event`, `dependency`
- `source`
  - Required
  - `EndpointRef`
- `target`
  - Required
  - `EndpointRef`
- `label`
  - Optional
- `directed`
  - Optional
  - Whether it has direction
- `style`
  - Optional
- `routing`
  - Optional
- `metadata`
  - Optional
- `extensions`
  - Optional

#### 11.4.1 EndpointRef

Endpoint object structure:

```json
{
  "node": "api-gateway",
  "port": "http-in"
}
```

Field descriptions:

- `node`
  - Required
  - References node ID
- `port`
  - Optional
  - References port ID under this node

#### 11.4.2 Routing

`routing` is a routing hint, not bound to a specific rendering engine.

```json
{
  "controlPoints": [
    { "x": 1, "y": 0, "z": 0 }
  ],
  "hint": "prefer-curved"
}
```

Field descriptions:

- `controlPoints`
  - Optional
  - Array of control points
- `hint`
  - Optional
  - Routing hint string, agreed upon by implementers

### 11.5 Group

Group represents a container, subsystem, bounding box, or aggregation area.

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

Field descriptions:

- `id`
  - Required
- `type`
  - Required
  - Recommended values: `container`, `cluster`, `swimlane`
- `label`
  - Optional
- `members`
  - Required
  - Array of member IDs
- `style`
  - Optional
- `metadata`
  - Optional
- `extensions`
  - Optional

Note:

- The schema does not distinguish whether `members` are nodes or groups; readers should parse based on context.

### 11.6 Annotation

Annotation is used for comments, titles, explanatory text, and legends.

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

Field descriptions:

- `id`
  - Required
- `type`
  - Required
- `text`
  - Required
- `anchor`
  - Optional
  - `AnnotationAnchor`
- `style`
  - Optional
- `metadata`
  - Optional
- `extensions`
  - Optional

#### 11.6.1 AnnotationAnchor

The anchor object must contain at least one of the following:

- `node`
- `edge`
- `group`

Example:

```json
{
  "edge": "edge-web-api"
}
```

Note:

- The schema constraint is `minProperties: 1`.
- This version does not enforce mutual exclusivity; if implementers write multiple anchor keys simultaneously, they should define their own priority.

## 12. Scene Profile

`scene` is an optional object used to express 3D placement and views.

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

### 12.1 Scene Fields

- `coordinateSystem`
  - Optional
  - v1 schema enum only allows: `right-handed-y-up`
- `unit`
  - Optional
  - v1 schema enum only allows: `world`
- `layout`
  - Optional
  - Layout algorithm source description
- `nodeTransforms`
  - Optional
  - Node transform mapping, key is node ID
- `layerTransforms`
  - Optional
  - Layer transform mapping, key is layer ID
- `views`
  - Optional
  - Array of viewpoints
- `extensions`
  - Optional

### 12.2 Transform

Spatial information for nodes and layers is unified as:

```json
{
  "position": { "x": 0, "y": 4, "z": 0 },
  "rotation": { "x": 0, "y": 0, "z": 0 },
  "scale": { "x": 1, "y": 1, "z": 1 }
}
```

Field descriptions:

- `position`
  - Optional
- `rotation`
  - Optional
- `scale`
  - Optional

Note:

- v1 does not require all three to appear simultaneously.
- Readers that do not support `rotation` or `scale` can ignore them.

### 12.3 LayoutRef

```json
{
  "algorithm": "core/hierarchical",
  "version": "1.0.0"
}
```

Field descriptions:

- `algorithm`
  - Required
  - `namespace/name`
- `version`
  - Optional
  - Layout engine version

Note:

- `layout` is reference information and does not guarantee completely consistent rendering results across different implementations.

### 12.4 View

View represents a named camera viewpoint.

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

Field descriptions:

- `id`
  - Required
- `label`
  - Optional
- `camera`
  - Required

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

Field descriptions:

- `projection`
  - Required
  - Enum: `perspective`, `orthographic`
- `position`
  - Required
- `target`
  - Required
- `fov`
  - Optional
  - Commonly used for perspective camera scenes
- `zoom`
  - Optional
  - Commonly used for orthographic camera scenes

Note:

- The schema does not enforce that `fov` must be present when `projection=perspective`, nor does it enforce that `zoom` must be present when `projection=orthographic`.
- Implementers can add semantic validation at the application layer.

## 13. Style Model

v1 only defines "suggested styles", not specific rendering effects.

Style objects in the schema allow additional fields; therefore, style is one of the few objects in v1 that explicitly leaves room for extension.

### 13.1 Standard Recommended Fields

- `fill`
- `stroke`
- `strokeWidth`
- `opacity`
- `label`
- `materialHint`

### 13.2 Non-Target Fields

The following content is not recommended to be written to standard fields:

- Hover state styles
- Selected state styles
- Animation timing details
- Engine-specific material parameters
- Internal cache of specific renderers

### 13.3 Style Parsing Recommendations

- Strict implementation: Read known fields according to schema, others can still be preserved because `Style.additionalProperties = true`
- Renderer implementation: Can ignore unsupported style keys
- Converter implementation: Try to preserve original style keys to avoid information loss

## 14. Extension Mechanism

### 14.1 Top-Level Extensions

Top-level `extensions` are used for vendor or domain extensions, and keys must use namespaces.

Example:

```json
{
  "extensions": {
    "com.example.myapp": {},
    "com.example.analytics": {}
  }
}
```

### 14.2 Object-Level Extensions

The following main business objects allow `extensions`:

- Core top level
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

Note:

- Not all objects in the schema allow `extensions`.
- For example, `EndpointRef`, `Routing`, `Transform`, `Camera`, `View` do not allow additional extension fields in v1 schema.

### 14.3 Difference Between metadata and extensions

- `metadata`
  - Used for business data
  - Oriented towards user domain model
  - Does not require namespace
- `extensions`
  - Used for vendor or specification extensions
  - Oriented towards tool capability extensions
  - Requires namespace keys

### 14.4 Extension Compatibility Recommendations

Readers should:

- Preserve `extensions` data that cannot be understood
- Not reject the entire document due to unknown extensions
- Only report errors in Strict Mode when fields break the schema

## 15. Package Archive

Package is for complete archiving, with the following top-level structure:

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

### 15.1 Package Top-Level Fields

- `format`
  - Required
  - Fixed value: `open3dflow-package`
- `schemaVersion`
  - Required
- `generator`
  - Optional
- `createdAt`
  - Optional
- `updatedAt`
  - Optional
- `document`
  - Required
  - A complete valid `open3dflow-core` document
- `workspace`
  - Optional
- `history`
  - Optional
- `assets`
  - Optional
- `extensions`
  - Optional

### 15.2 Workspace

`workspace` is used to store application workspace state and should not enter Core.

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

Field descriptions:

- `activeViewId`
  - Optional
  - References `scene.views[].id`
- `theme`
  - Optional
- `editorHints`
  - Optional
  - Allows arbitrary key-value pairs
- `selection`
  - Optional
- `extensions`
  - Optional

#### 15.2.1 Selection

```json
{
  "nodes": ["web-app"],
  "edges": ["edge-1"],
  "groups": ["vpc-1"]
}
```

Field descriptions:

- `nodes`
  - Optional
  - Array of selected node IDs
- `edges`
  - Optional
  - Array of selected edge IDs
- `groups`
  - Optional
  - Array of selected group IDs

### 15.3 HistoryEntry

`history` is an array of history snapshots. In v1, each history item is a complete snapshot, not a diff.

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

Field descriptions:

- `id`
  - Required
- `label`
  - Optional
- `description`
  - Optional
- `createdAt`
  - Required
- `document`
  - Required
  - Complete Core document snapshot
- `extensions`
  - Optional

### 15.4 Asset

`assets` describes external resources referenced by the Package.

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

Field descriptions:

- `id`
  - Required
- `kind`
  - Required
  - Enum: `icon`, `texture`, `font`, `shape-pack`, `other`
- `uri`
  - Required
- `mimeType`
  - Optional
- `integrity`
  - Optional
  - Integrity check string
- `metadata`
  - Optional
- `extensions`
  - Optional

## 16. Parsing Process Recommendations

The following process applies to implementing importers, viewers, or converters.

### 16.1 Parsing Core

1. Read JSON.
2. Check if the top-level `format` is `open3dflow-core`.
3. In Strict Mode, validate according to [core.schema.json](../schemas/core.schema.json).
4. Parse `document`.
5. If `scene` exists, parse the scene; otherwise, perform default layout.
6. Read and preserve `extensions`.
7. Degrade unknown `shapeRef` and unknown `type`.

### 16.2 Parsing Package

1. Read JSON.
2. Check if the top-level `format` is `open3dflow-package`.
3. In Strict Mode, validate according to [package.schema.json](../schemas/package.schema.json).
4. Parse the top-level `document` according to Core logic.
5. Parse `workspace`.
6. If version browsing is needed, parse each `HistoryEntry.document` in `history`.
7. Parse `assets`, but do not download external resources by default during parsing.

### 16.3 Reference Integrity Recommendations

The schema currently does not handle cross-field reference integrity validation. Implementers are recommended to additionally check:

- `node.layer` must reference an existing layer
- `edge.source.node` / `edge.target.node` must reference an existing node
- `edge.source.port` / `edge.target.port`, if present, should reference an existing port under the corresponding node
- `group.members` should reference existing nodes or groups
- `workspace.activeViewId`, if present, should reference an existing `scene.views[].id`

## 17. Generation Process Recommendations

Generators are recommended to follow these rules when outputting files:

1. Clearly choose to output Core or Package.
2. Always write the correct `format` constant.
3. Always write `schemaVersion`.
4. Perform a local schema validation before exporting in Strict Mode.
5. If outputting Core:
   - At least write out `document.layers`, `document.nodes`, `document.edges`, `document.groups`, `document.annotations`
6. If outputting Package:
   - The top-level `document` must be a complete Core document, do not just stuff `document.document`
7. Try to preserve unknown `metadata` and `extensions`.

## 18. Compatibility and Migration Rules

### 18.1 Unknown Fields

- Strict Mode: Unknown fields are directly considered invalid.
- Lenient Mode: Unknown fields can be ignored, but it is recommended to preserve original data for write-back.

### 18.2 Unknown Types

- Unknown `type`: Treat as generic object.
- Unknown `shapeRef`: Degrade in the order of `fallbackShapeRef`, default shape of the same category, `core/box`.
- Unknown `layout.algorithm`: Ignore, only use existing coordinates or local layout engine.

### 18.3 Missing Scene

If `scene` is missing:

1. Read `document`
2. Automatically generate spatial positions according to the implementation's default layout algorithm
3. Generate a default viewpoint

### 18.4 Missing Optional Arrays

- In Core, `groups` and `annotations` are not optional fields and must exist in Strict Mode.
- In Package, `history` and `assets` can be missing.
- In Lenient Mode, readers can treat missing optional containers as empty containers, but should supplement them to the standard structure when writing back.

### 18.5 Version Compatibility Commitment

#### 18.5.1 Version Number Semantics

Open3DFlow uses Semantic Versioning (SemVer): `major.minor.patch`

- **Major version (major)**: Contains breaking changes, does not guarantee backward compatibility
- **Minor version (minor)**: New features, maintains backward compatibility
- **Patch version (patch)**: Bug fixes and documentation clarifications, fully backward compatible

#### 18.5.2 Breaking Change Definition

The following changes **MUST** increment the major version number:

1. **Removing required fields**
   - Example: Removing the `node.label` field

2. **Changing field types**
   - Example: Changing `layer.order` from `number` to `string`

3. **Changing field semantics**
   - Example: Changing `node.layer` from layer ID to layer name

4. **Tightening constraints**
   - Example: Changing an optional field to required
   - Example: Narrowing enum value range

5. **Changing reference rules**
   - Example: Requiring `shapeRef` to include namespace

#### 18.5.3 Non-Breaking Changes

The following changes **CAN** be made in minor version numbers:

1. **Adding optional fields**
   - Old version parsers will ignore new fields (except `additionalProperties: false`)

2. **Relaxing constraints**
   - Example: Changing a required field to optional
   - Example: Expanding enum value range

3. **Adding object types**
   - Example: Adding `Connector` object type

4. **Deprecating fields** (but not removing)
   - Use `deprecated` marker, preserve for at least one major version cycle

#### 18.5.4 Backward Compatibility Commitment

**Compatibility within the same major version**:

- 1.x version parsers **MUST** be able to read all documents from 1.0 to 1.x
- 1.x version generators **SHOULD** generate 1.0 compatible documents (unless using new features)

**Cross-major version compatibility**:

- 2.0 parsers **SHOULD** attempt to read 1.x documents (best effort)
- 2.0 parsers **DO NOT GUARANTEE** correct parsing of all semantics in 1.x documents

#### 18.5.5 Version Negotiation Mechanism

**Parser behavior**:

1. **Read `schemaVersion` field**
   ```json
   {
     "format": "open3dflow-core",
     "schemaVersion": "2.1.0"
   }
   ```

2. **Version matching rules**:
   - If parser version = document version: Parse normally
   - If parser version > document version (same major version): Parse normally (backward compatible)
   - If parser version < document version (same major version): Attempt to parse, ignore unknown fields
   - If parser major version ≠ document major version: Warn user, attempt degraded parsing

3. **Error handling**:
   ```json
   {
     "error": "VersionMismatchWarning",
     "message": "Document version 2.0.0 is higher than parser version 1.5.0, may not be fully parsed",
     "parserVersion": "1.5.0",
     "documentVersion": "2.0.0"
   }
   ```

#### 18.5.6 Version Upgrade Path

**Upgrading from 1.x to 2.x**:

Each major version upgrade **MUST** provide:

1. **Changelog** (CHANGELOG.md)
   - List all breaking changes
   - List new features
   - List deprecated features

2. **Migration guide** (MIGRATION.md)
   - Provide field mapping table
   - Provide example code
   - Provide automated migration tool (if possible)

3. **Transition period support**
   - New version parsers should support old version documents for at least 6 months
   - Provide "compatibility mode" switch

**Example migration guide**:

```markdown
## Migrating from 1.x to 2.0

### Breaking Changes

1. `node.shape` renamed to `node.shapeRef`
   - Old: `"shape": "box"`
   - New: `"shapeRef": "core/box"`

2. `layer.zIndex` renamed to `layer.order`
   - Old: `"zIndex": 0`
   - New: `"order": 0`

### Automated Migration Script

\`\`\`bash
npx open3dflow-migrate --from 1.x --to 2.0 input.json output.json
\`\`\`
```

#### 18.5.7 Version Detection Example

**TypeScript implementation**:

```typescript
function parseOpen3DFlow(json: string): FlowGraph {
  const doc = JSON.parse(json);

  // Check format
  if (doc.format !== 'open3dflow-core' && doc.format !== 'open3dflow-package') {
    throw new Error(`Unsupported format: ${doc.format}`);
  }

  // Check version
  const docVersion = parseVersion(doc.schemaVersion);
  const parserVersion = parseVersion('1.0.0'); // Current parser version

  if (docVersion.major > parserVersion.major) {
    console.warn(`Document version ${doc.schemaVersion} is higher than parser version, may not be fully parsed`);
  }

  if (docVersion.major < parserVersion.major) {
    console.info(`Using compatibility mode to parse old version document ${doc.schemaVersion}`);
    return parseLegacy(doc);
  }

  return parseNormal(doc);
}
```

Breaking changes must increment the major version number.

## 19. Reference Integrity

### 19.1 Reference Constraints

Open3DFlow documents contain multiple reference relationships. Implementers **MUST** validate the following reference integrity:

#### 19.1.1 Required References

The following reference fields must point to objects that **MUST exist**, otherwise the document is invalid:

- `node.layer` → Must reference an existing layer ID in `document.layers[]`
- `edge.source.node` → Must reference an existing node ID in `document.nodes[]`
- `edge.target.node` → Must reference an existing node ID in `document.nodes[]`
- `group.members[]` → Each member must reference an existing `node.id` or `group.id`
- `annotation.anchor.node` → If present, must reference an existing node ID
- `annotation.anchor.edge` → If present, must reference an existing edge ID
- `annotation.anchor.group` → If present, must reference an existing group ID

#### 19.1.2 Optional References

The following reference fields, if present, **SHOULD** point to existing objects, but missing references should not cause the entire document to be rejected:

- `edge.source.port` → Should reference an existing port ID under `source.node`
- `edge.target.port` → Should reference an existing port ID under `target.node`
- `workspace.activeViewId` → Should reference an existing view ID in `scene.views[]`

**Handling recommendations**:
- If port reference is invalid, ignore the port field and use the node center as the connection point
- If view reference is invalid, use the first available view or generate a default view

### 19.2 Circular Reference Detection

#### 19.2.1 Prohibited Circular References

The following situations **MUST** be detected and rejected:

- **Group cycles**: `group.members` must not directly or indirectly contain itself
  - Example: `G1 → G2 → G3 → G1` is illegal
- **Layer cycles**: Although there are no direct references between layers, `layer.order` must be unique and conflict-free

**Detection algorithm recommendation**:
```
function detectGroupCycle(groupId, visited = new Set()):
  if groupId in visited:
    throw Error("Detected group circular reference")
  visited.add(groupId)
  for memberId in group.members:
    if member is Group:
      detectGroupCycle(memberId, visited)
```

#### 19.2.2 Allowed Circular References

The following situations are **legal**:

- **Edge self-loop**: `edge.source.node === edge.target.node` is allowed (represents self-loop)
- **Bidirectional edges**: Two edges in opposite directions (A→B and B→A) are allowed

### 19.3 Reference Integrity Validation Timing

Implementers **SHOULD** perform reference integrity validation at the following times:

1. **Validation during parsing** (Strict Mode)
   - Execute immediately after JSON Schema validation passes
   - Any reference error should cause parsing to fail
   - Return clear error information indicating which reference is invalid

2. **Lenient validation** (Lenient Mode)
   - Log reference errors but do not reject the document
   - Attempt to fix or ignore invalid references
   - Warn users in logs

3. **Validation during generation**
   - Execute before serializing to JSON
   - Ensure output document references are complete

### 19.4 Error Reporting Format

Reference integrity errors **SHOULD** be reported using the following format:

```json
{
  "error": "ReferenceIntegrityError",
  "code": "INVALID_NODE_LAYER_REF",
  "message": "Node 'node-123' references non-existent layer 'layer-999'",
  "path": "document.nodes[5].layer",
  "details": {
    "nodeId": "node-123",
    "invalidLayerId": "layer-999",
    "availableLayers": ["layer-1", "layer-2"]
  }
}
```

**Standard error codes**:

| Error Code | Description |
|------------|-------------|
| `INVALID_NODE_LAYER_REF` | Node references non-existent layer |
| `INVALID_EDGE_SOURCE_REF` | Edge source node does not exist |
| `INVALID_EDGE_TARGET_REF` | Edge target node does not exist |
| `INVALID_PORT_REF` | Port reference is invalid |
| `INVALID_GROUP_MEMBER_REF` | Group member reference is invalid |
| `CIRCULAR_GROUP_REF` | Detected group circular reference |
| `INVALID_VIEW_REF` | Workspace references non-existent view |

### 19.5 Reference Repair Strategies

In Lenient Mode, implementers **CAN** attempt the following repair strategies:

1. **Missing layer reference**
   - If a node references a non-existent layer, create a default layer
   - Or move the node to the first available layer

2. **Missing node reference**
   - If an edge references a non-existent node, delete the edge
   - Or create a placeholder node (marked as `type: "placeholder"`)

3. **Circular reference**
   - Break the last reference in the circular chain
   - Or flatten all groups in the cycle

**Note**: Repair strategies may change document semantics and should clearly inform users.

## 20. Security Considerations

### 20.1 General Security Principles

Open3DFlow documents are pure data format and **do not contain executable code**. However, implementers still need to pay attention to the following security risks when processing documents.

### 20.2 External Resource Loading

#### 20.2.1 URI Security

The `uri` field in the `assets` array may point to external resources. Implementers **MUST**:

1. **Validate URI protocol**
   - Only allow `https://`, `http://`, `data:` protocols
   - Prohibit dangerous protocols like `file://`, `javascript:`, `vbscript:`

2. **Prevent SSRF attacks**
   - Should not automatically load external resources
   - Should obtain user consent before loading
   - Prohibit access to internal network addresses (`127.0.0.1`, `10.0.0.0/8`, `192.168.0.0/16`, etc.)

3. **Verify integrity**
   - If `integrity` field is provided (e.g., `sha256-...`), **MUST** verify resource hash
   - If hash does not match, **MUST** refuse to load

**Example**:
```json
{
  "id": "aws-icons",
  "kind": "shape-pack",
  "uri": "https://cdn.example.com/shapes/aws.json",
  "integrity": "sha256-abc123...",
  "mimeType": "application/json"
}
```

#### 20.2.2 MIME Type Validation

When loading external resources, **SHOULD** verify that the HTTP response's `Content-Type` matches the `mimeType` field to prevent content type confusion attacks.

### 20.3 Extension Data Security

#### 20.3.1 Extension Sandbox

The `extensions` field can contain arbitrary JSON data. Implementers **MUST**:

1. **Do not execute extension code**
   - Even if extension data looks like code (e.g., contains JavaScript strings), it should not be executed
   - Extension data should be treated as pure data

2. **Limit extension size**
   - A single extension object should not exceed 1MB
   - Total extension data should not exceed 50% of document size

3. **Prevent prototype pollution**
   - Use `JSON.parse()` when parsing JSON, not `eval()`
   - Avoid directly merging extension data into the prototype chain

#### 20.3.2 XSS Protection

If implementers render documents in a Web environment, they **MUST**:

1. **Escape user input**
   - Text fields like `node.label`, `edge.label`, `layer.label` may contain HTML tags
   - Must perform HTML escaping before rendering or use `textContent` instead of `innerHTML`

2. **Sanitize SVG content**
   - If `shapeRef` points to custom SVG, must sanitize `<script>` tags and event handlers

### 20.4 Denial of Service (DoS) Protection

#### 20.4.1 File Size Limits

Implementers **SHOULD** limit document size to prevent memory exhaustion:

- **Core documents**: Recommended not to exceed 10MB
- **Package documents**: Recommended not to exceed 50MB (including history snapshots)
- **Single history snapshot**: Recommended not to exceed 10MB

#### 20.4.2 Complexity Limits

Implementers **SHOULD** limit document complexity:

- **Node count**: Recommended not to exceed 10,000
- **Edge count**: Recommended not to exceed 50,000
- **Nesting depth**: Group nesting should not exceed 10 levels
- **History snapshot count**: Recommended not to exceed 100

When limits are exceeded, should refuse parsing or warn users.

#### 20.4.3 Parsing Timeout

Implementers **SHOULD** set a timeout for parsing operations (recommended 30 seconds) to prevent maliciously constructed documents from causing infinite loops.

### 20.5 Privacy Protection

#### 20.5.1 Sensitive Information Leakage

The following fields in documents may contain sensitive information:

- `metadata`: May contain author, organization, project name, etc.
- `node.label`: May contain server addresses, database names, etc.
- `generator.name`: Exposes the tool used

**Recommendations**:
- Before exporting documents, provide an "anonymization" option to remove sensitive metadata
- Should not store passwords, API keys, or other credentials in `metadata`

#### 20.5.2 Location Information

Although Open3DFlow is not a geographic information format, 3D coordinates may indirectly expose physical layout information (such as data center rack positions).

**Recommendations**:
- If documents contain sensitive location information, should use encrypted transmission (HTTPS)
- Consider providing coordinate obfuscation options

### 20.6 Transmission Security

Open3DFlow documents **do not provide** built-in encryption or signature mechanisms. If you need to protect document confidentiality and integrity, you **MUST** use transport layer security measures:

- **Confidentiality**: Use HTTPS/TLS transmission
- **Integrity**: Use HTTPS/TLS or independent digital signatures (such as JWS)
- **Authentication**: Use OAuth 2.0, API keys, and other mechanisms to control access

### 20.7 Security Checklist

Implementers **SHOULD** complete the following security checks before release:

- [ ] Prohibit executing code in extension data
- [ ] Verify protocol and integrity of all external URIs
- [ ] HTML escape user-input text
- [ ] Limit document size and complexity
- [ ] Set parsing timeout
- [ ] Prevent SSRF attacks (prohibit access to internal network addresses)
- [ ] Use HTTPS to transmit sensitive documents
- [ ] Provide anonymization export option

## 21. Performance Guidance

### 21.1 Document Size Recommendations

**Recommended limits**:

| Format | File Size | Node Count | Edge Count | Description |
|--------|-----------|------------|------------|-------------|
| Core | ≤ 10 MB | ≤ 10,000 | ≤ 50,000 | Cross-tool exchange format |
| Package | ≤ 50 MB | ≤ 10,000 | ≤ 50,000 | Editor archive format |

**Handling exceeding limits**:

- Implementers **SHOULD** check file size before parsing
- Implementers **CAN** refuse to parse oversized documents and return clear error messages
- Implementers **CAN** provide "large document mode" (streaming parsing, lazy loading, LOD rendering)

### 21.2 Parsing Performance

**Time complexity requirements**:

- Reference integrity validation: O(n), where n is the total number of nodes + edges + layers + groups + annotations
- Circular reference detection: O(n), using topological sorting or DFS
- JSON Schema validation: O(n)

**Recommended implementation strategies**:

1. **Streaming parsing**: Use SAX/streaming JSON parser to handle large documents
2. **Lazy validation**: Parse structure first, validate reference integrity asynchronously in background
3. **Incremental rendering**: Prioritize rendering visible areas, lazy load off-screen nodes
4. **Index building**: Build `id → object` mapping table during parsing to speed up reference lookup

**Example (JavaScript)**:

```javascript
// Build index to speed up reference lookup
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

// O(1) reference lookup
function validateNodeLayerRef(node, index) {
  if (!index.layers.has(node.layer)) {
    throw new Error(`INVALID_NODE_LAYER_REF: node ${node.id} references non-existent layer ${node.layer}`);
  }
}
```

### 21.3 Rendering Performance

**3D scene optimization**:

1. **Frustum Culling**: Only render nodes within camera view
2. **LOD** (Level of Detail): Use simplified geometry for distant nodes
3. **Instanced Rendering**: Batch render nodes with the same shape
4. **Occlusion Culling**: Skip occluded nodes

**Text rendering optimization**:

- Distance threshold: Hide text labels when camera distance > 25 units
- SDF fonts: Use Signed Distance Field technology to render clear text
- Billboard mode: Text always faces camera, reducing redraws

**Edge rendering optimization**:

- Bezier curve subdivision: Dynamically adjust curve segment count based on camera distance
- Cross-layer edge batching: Merge edges with the same style into a single draw call

### 21.4 Memory Management

**Recommended strategies**:

1. **Object pooling**: Reuse geometry and material objects
2. **Texture compression**: Use WebP/AVIF format to store resources
3. **Garbage collection**: Promptly release unused 3D objects (call `dispose()`)
4. **Weak references**: Use WeakMap for caching to avoid memory leaks

**Memory budget** (browser environment):

| Document Scale | Memory Usage | Description |
|----------------|--------------|-------------|
| 100 nodes | ≤ 50 MB | Mobile target |
| 1,000 nodes | ≤ 200 MB | Desktop target |
| 10,000 nodes | ≤ 1 GB | Large document mode |

### 21.5 Network Transmission Optimization

**Compression**:

- Use gzip or Brotli to compress JSON (typically reduces size by 70~80%)
- HTTP response header: `Content-Encoding: br`

**Chunked loading**:

- Package format supports external resource references (`assets[].uri`)
- Load core document first, load resources on demand

**Caching strategy**:

- Core documents: `Cache-Control: public, max-age=31536000, immutable` (content-addressed)
- Package documents: `Cache-Control: private, max-age=3600` (user-private)

## 22. Error Handling

### 22.1 Error Classification

Open3DFlow implementers **SHOULD** distinguish the following error types:

| Error Type | Severity | Handling Strategy |
|------------|----------|-------------------|
| **Syntax error** | Fatal | Refuse parsing, return error message |
| **Reference integrity error** | Fatal | Refuse parsing, return error message |
| **Security error** | Fatal | Refuse parsing, log security event |
| **Unknown field** | Warning | Ignore field, continue parsing |
| **Unknown shapeRef** | Warning | Use fallbackShapeRef |
| **Unknown type** | Warning | Use default type |
| **Missing optional field** | Info | Use default value |

### 22.2 Error Code Specification

Implementers **SHOULD** use the following error codes:

**Syntax errors (1xxx)**:

- `1001 INVALID_JSON`: JSON syntax error
- `1002 INVALID_SCHEMA`: Does not conform to JSON Schema
- `1003 MISSING_REQUIRED_FIELD`: Missing required field
- `1004 INVALID_FIELD_TYPE`: Field type error

**Reference integrity errors (2xxx)**:

- `2001 INVALID_NODE_LAYER_REF`: Node references non-existent layer
- `2002 INVALID_EDGE_SOURCE_REF`: Edge references non-existent source node
- `2003 INVALID_EDGE_TARGET_REF`: Edge references non-existent target node
- `2004 INVALID_GROUP_MEMBER_REF`: Group references non-existent member
- `2005 CIRCULAR_GROUP_REF`: Group member circular reference
- `2006 INVALID_ANNOTATION_TARGET_REF`: Annotation references non-existent target

**Security errors (3xxx)**:

- `3001 UNSAFE_URI_SCHEME`: Unsafe URI protocol
- `3002 SSRF_RISK`: SSRF attack risk (internal network address)
- `3003 XSS_RISK`: XSS attack risk (unescaped HTML)
- `3004 DOCUMENT_TOO_LARGE`: Document exceeds size limit
- `3005 TOO_MANY_NODES`: Node count exceeds limit
- `3006 TOO_MANY_EDGES`: Edge count exceeds limit
- `3007 PARSE_TIMEOUT`: Parsing timeout

**Compatibility warnings (4xxx)**:

- `4001 UNKNOWN_FIELD`: Unknown field (ignored)
- `4002 UNKNOWN_SHAPE_REF`: Unknown shape reference (using fallback)
- `4003 UNKNOWN_NODE_TYPE`: Unknown node type (using default value)
- `4004 UNSUPPORTED_SCHEMA_VERSION`: Unsupported schema version

### 22.3 Error Response Format

Implementers **SHOULD** return structured error information:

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

**Field descriptions**:

- `code`: Error code (string, for easy matching)
- `type`: Error type (enum value)
- `message`: Human-readable error description
- `path`: JSON Path to locate error position
- `severity`: Severity (`error` | `warning` | `info`)

### 22.4 Lenient Mode

Implementers **CAN** provide lenient parsing mode:

- Ignore unknown fields (instead of reporting errors)
- Automatically fix reference errors (delete invalid edges, use default layer)
- Degraded rendering (use fallback for unknown shapes)

**Example configuration**:

```javascript
const parser = new Open3DFlowParser({
  mode: 'lenient',
  onWarning: (warning) => console.warn(warning),
  fallbackShapeRef: 'core/box',
  autoFixReferences: true
});
```

### 22.5 Error Recovery Strategies

**Reference error recovery**:

- Node references non-existent layer → Move to default layer (`layer.order = 0`)
- Edge references non-existent node → Delete the edge
- Group references non-existent member → Remove the member from the group

**Shape error recovery**:

- Unknown `shapeRef` → Use `fallbackShapeRef`
- Missing `fallbackShapeRef` → Use `core/box`

**Scene error recovery**:

- Missing `scene` → Use automatic layout algorithm to generate coordinates
- Invalid coordinates (NaN/Infinity) → Use `(0, 0, 0)`

## 23. Extension Implementation Recommendations

### 23.1 Custom Node Types

Recommendations:

- Use one of the existing public `type` values, or define your own type
- If defining your own type, still provide a `shapeRef` that can be understood by generic viewers

### 23.2 Custom Shape Packs

Recommendations:

- Use namespaced `shapeRef`
- Declare `shape-pack` in Package's `assets`
- Use `fallbackShapeRef` when readers cannot find the shape pack

#### Shape Pack Format Example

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

#### Referencing Shape Pack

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

### 23.3 Image and Texture Resources

#### Resource Reference Strategy

**Recommended priority**:

1. **External HTTPS URL** (recommended) — CDN caching, independent management
2. **Data URI** (self-contained document) — Single file distribution, but large size
3. **Relative path** (ZIP container) — Future extension

#### External Resource Example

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

#### Data URI Embedded Example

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

#### Image Format Recommendations

| Format | Use Case | Advantages | Disadvantages |
|--------|----------|------------|---------------|
| **SVG** | Icons, simple graphics | Vector, scalable, small size | Poor performance for complex graphics |
| **PNG** | Transparent background images | Lossless, supports transparency | Larger size |
| **WebP** | Photos, complex graphics | Small size (30% smaller than PNG) | Not supported by older browsers |
| **JPEG** | Photos | Small size | Lossy, no transparency support |

#### Resource Size Limits

**Recommended limits**:

- Single image: ≤ 2 MB
- Single shape pack: ≤ 5 MB
- Total of all resources: ≤ 20 MB (Package format)

**Handling exceeding limits**:

- Implementers **SHOULD** check resource size before loading
- Implementers **CAN** refuse to load oversized resources and use fallback

#### Security Considerations

**Allowed URI protocols**:

- `https://` (recommended)
- `http://` (development environment only)
- `data:` (embedded resources)

**Prohibited URI protocols**:

- `file://` (local file access)
- `javascript:` (XSS risk)
- `ftp://` (insecure)

**SSRF protection**:

Implementers **MUST** reject the following target addresses:

- Internal network addresses (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16)
- Local loopback (127.0.0.0/8, ::1)
- Link-local addresses (169.254.0.0/16, fe80::/10)
- Cloud metadata service (169.254.169.254)

#### Integrity Verification

Use Subresource Integrity (SRI) to verify resources:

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

**Verification process**:

1. Download resource
2. Calculate SHA-256 hash
3. Compare with `integrity` field
4. Refuse to load if mismatch

### 23.4 Domain Extensions

Examples:

- Cloud architecture tags
- Runtime metrics
- Cost attributes
- Monitoring alert attributes

Recommended placement:

- Business semantics: `metadata`
- Tool capability extensions: `extensions`

## 24. Minimal Example

The following example is a valid Core structure:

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

## 25. Typical Application Scenarios

Open3DFlow is designed as an open document protocol that can be directly consumed or indirectly hosted by different types of applications, such as:

- Standalone 3D flowchart editors and viewers
- Architecture design tools
- Embedded interactive diagrams in document systems
- Diagram components in whiteboards, knowledge bases, and collaboration platforms
- Graph data carriers exported to static documents or other container formats

Implementation examples:

- Browser applications directly read JSON and render
- Desktop applications read JSON and provide editing capabilities
- Server-side converts JSON to images, HTML, or other intermediate formats
- PDFs, presentation documents, or knowledge base entries save Open3DFlow documents as embedded data or associated resources

Note:

- Open3DFlow itself defines the graph document protocol, not the specific container protocol.
- If a container format (such as PDF, ZIP, database record, rich text block) hosts Open3DFlow data, the container layer encapsulation is not within the scope of this specification.

## 26. Non-Goals

The v1 draft does not mandate the definition of:

- Real-time collaboration protocol
- Binary packaging format
- Animation timeline
- Runtime interaction state
- Permissions and access control

These contents can be supplemented in subsequent specifications or extensions.

## 27. Recommended Implementation Roadmap

For any application wishing to implement Open3DFlow, it is recommended to work in the following order:

1. First implement Core reading, validation, and rendering.
2. Then implement Scene coordinate and viewpoint restoration.
3. If complete archiving is needed, then implement Package's `workspace`, `history`, `assets`.
4. Add cross-field reference integrity validation.
5. Establish compatibility testing to verify read-write consistency between different implementations.
