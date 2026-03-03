# Contributing to Open3DFlow

Thank you for your interest in contributing to Open3DFlow! This document provides guidelines for contributing to the specification.

## About Open3DFlow

Open3DFlow is a **specification project**, not a code repository. It defines an open standard for 3D flowchart and architecture diagram interchange format.

## How to Contribute

### Reporting Issues

- Use [GitHub Issues](https://github.com/zhangdk/open3dflow/issues) to report problems with the specification
- Clearly describe the issue: ambiguity, inconsistency, or missing information
- Provide examples demonstrating the problem
- Suggest potential solutions if possible

### Proposing Changes

1. **Open an Issue First**
   - Discuss your proposed changes before submitting a PR
   - Explain the motivation and use cases
   - Get feedback from maintainers and community

2. **Fork and Create a Branch**
   ```bash
   git clone https://github.com/your-username/open3dflow.git
   cd open3dflow
   git checkout -b feature/your-feature-name
   ```

3. **Make Your Changes**
   - Update specification documents (`spec/spec.md` or `spec/spec.zh-CN.md`)
   - Update JSON Schemas if needed (`schemas/core.schema.json` or `schemas/package.schema.json`)
   - Add examples demonstrating the changes (`examples/`)
   - Keep both English and Chinese versions in sync

4. **Validate Your Changes**
   - Ensure JSON Schema files are valid JSON
   - Validate example files against the schemas
   - Check that all links in documentation are working

5. **Submit a Pull Request**
   - Provide a clear description of the changes
   - Reference the related issue
   - Explain backward compatibility impact

### Specification Change Process

1. **Proposal** - Open an issue with detailed proposal
2. **Discussion** - Community feedback and refinement
3. **Draft** - Create PR with specification changes
4. **Review** - Maintainers and community review
5. **Approval** - Merge after consensus
6. **Release** - Include in next version release

### Version Management

- **Patch** (0.1.x) - Clarifications, typo fixes, non-breaking changes
- **Minor** (0.x.0) - New optional fields, backward-compatible additions
- **Major** (x.0.0) - Breaking changes, required field changes

### Documentation Style

- Use clear, concise language
- Provide examples for complex concepts
- Maintain consistency with existing style
- Keep both English and Chinese versions synchronized

### Adding Examples

- Place examples in `examples/` directory
- Use `.open3dflow.json` extension
- Ensure examples are valid JSON
- Include comments explaining key features (in a separate `.md` file)

### Community Guidelines

- Be respectful and constructive
- Focus on technical merit
- Welcome diverse perspectives
- Help newcomers

## Questions?

- Open an issue for specification questions
- Check existing issues and discussions first
- Be patient - maintainers are volunteers

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
