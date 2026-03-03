# Open3DFlow

**Open3DFlow** is an open standard for 3D flowchart and architecture diagram interchange format.

[中文版](./README.zh-CN.md)

## Overview

Open3DFlow provides a JSON-based format specification for representing 3D flowcharts, architecture diagrams, and other spatial visualizations. It enables interoperability between different tools and platforms.

## Specification

- [English Specification](./spec/spec.md)
- [中文规范](./spec/spec.zh-CN.md)

## JSON Schemas

- [Core Schema](./schemas/core.schema.json) - Core document structure
- [Package Schema](./schemas/package.schema.json) - Package format for bundled documents

## Examples

See [examples/](./examples/) directory for sample Open3DFlow documents.

## Implementations

### Official Implementations

- **Zedlo** - 3D flowchart editor with full Open3DFlow support
  - Repository: [Zedlo Project](../zedlo)
  - TypeScript implementation included in Zedlo source code

### Community Implementations

Contributions welcome! If you've implemented Open3DFlow support in your tool, please submit a PR to add it here.

## Contributing

Contributions to the specification are welcome! Please:

1. Open an issue to discuss proposed changes
2. Submit a PR with specification updates
3. Include examples demonstrating the changes

## License

MIT License - see [LICENSE](./LICENSE) for details.

## Version

Current version: 0.1.0
