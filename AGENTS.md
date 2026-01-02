# Documentation Agents for wgpu4k

This document describes the standard documentation agents used in the wgpu4k project.

## Overview

The wgpu4k project uses several documentation agents to maintain and generate consistent, up-to-date documentation across all components. This documentation site is the official documentation for wgpu4k, while the actual implementation code resides in the Git submodules.

## Available Agents

### 1. Documentation Generator Agent

**Purpose**: Automatically generates comprehensive documentation from source code in the submodules.

**Features**:
- Extracts documentation from Kotlin/KDoc comments in submodules
- Generates API reference documentation
- Creates module overview pages
- Maintains consistent formatting across documentation

**Usage**:
Since this is a documentation-only project, documentation generation would be run from the submodules:
```bash
# From within each submodule directory
cd wgpu4k
./gradlew generateDocumentation
```

### 2. API Reference Agent

**Purpose**: Generates detailed API reference documentation from the submodules.

**Features**:
- Documents all public classes, interfaces, and functions from submodules
- Includes parameter descriptions and return types
- Generates cross-reference links between related APIs
- Supports versioning and deprecation notices

**Configuration**:
Configuration would be managed within each submodule's build system.

### 3. Code Sample Agent

**Purpose**: Extracts and formats code samples from the submodules for documentation.

**Features**:
- Identifies code samples marked with special annotations in submodule code
- Preserves syntax highlighting
- Generates executable snippets
- Maintains sample code in sync with actual implementation in submodules

**Annotation Format**:
```kotlin
// @sample start: basic-usage
fun main() {
    println("Hello, wgpu4k!")
}
// @sample end
```

### 4. Architecture Diagram Agent

**Purpose**: Generates architecture diagrams from structured documentation.

**Features**:
- Creates Mermaid.js diagrams
- Generates component relationship diagrams
- Supports platform-specific architecture views
- Integrates with existing documentation

**Example**:
```mermaid
graph TD
    A[WebGPU API] --> B[wgpu4k Binding]
    B --> C[Platform Backends]
    C --> D1[Web Browser]
    C --> D2[Native Platforms]
```

## Project Structure

This documentation project contains:
- MkDocs configuration and documentation files
- Git submodules pointing to the actual wgpu4k implementation:
  - `wgpu4k/` - Main wgpu4k library
  - `webgpu-ktypes/` - WebGPU Kotlin types
  - `wgpu4k-native/` - Native bindings

## Documentation Workflow

1. **Documentation updates** are made in this repository
2. **Code changes** are made in the respective submodules
3. **API documentation** is generated from the submodules and incorporated here
4. **Diagrams and examples** are maintained in this documentation repository

## Integration with MkDocs

The documentation uses MkDocs with Material theme:
- Configuration in `mkdocs.yml`
- Markdown files in `docs/` directory
- Generated content would be incorporated from submodules

## Best Practices

1. **Keep documentation in sync**: When updating code in submodules, update corresponding documentation
2. **Use consistent formatting**: Follow the established Markdown style guide
3. **Document new features**: Add documentation for new features in the appropriate submodule
4. **Review generated content**: Verify accuracy of generated documentation

## Submodule Management

To work with the submodules:

```bash
# Clone with submodules
git clone --recursive https://github.com/wgpu4k/wgpu4k-documentation.git

# Or initialize submodules after cloning
git submodule update --init --recursive

# Update submodules
git submodule update --remote
```

Each submodule has its own build system and documentation generation capabilities that can be used to generate content for this documentation site.
