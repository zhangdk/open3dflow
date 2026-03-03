# Security Policy

## Reporting Security Issues

If you discover a security issue in the Open3DFlow specification (such as ambiguities that could lead to security vulnerabilities in implementations), please report it privately.

**Please do not report security issues through public GitHub issues.**

Instead, please send an email to: security@zedlo.dev

Include the following information:
- Description of the security concern
- Affected specification sections
- Potential impact on implementations
- Suggested fixes (if any)

## Response Timeline

- **Initial Response**: Within 48 hours
- **Status Update**: Within 7 days
- **Resolution**: Depends on severity and complexity

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 0.1.x   | :white_check_mark: |

## Security Considerations for Implementers

When implementing Open3DFlow parsers and renderers, consider:

1. **Input Validation**
   - Validate all JSON input against schemas
   - Sanitize user-provided strings (labels, descriptions)
   - Limit resource references to prevent SSRF attacks

2. **Resource Limits**
   - Set maximum node/edge counts
   - Limit recursion depth for nested structures
   - Prevent memory exhaustion from large documents

3. **External Resources**
   - Validate URLs before fetching
   - Implement timeouts for resource loading
   - Sandbox external content rendering

4. **XSS Prevention**
   - Escape HTML in labels and descriptions
   - Sanitize markdown if rendered
   - Use Content Security Policy

## Acknowledgments

We appreciate responsible disclosure and will acknowledge security researchers who help improve Open3DFlow security.
