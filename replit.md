# Overview

E2B is an open-source infrastructure platform that provides secure, isolated cloud sandboxes for running AI-generated code. The project consists of multiple components including SDKs (JavaScript/TypeScript and Python), a CLI tool for template management, a web application (documentation/dashboard), and supporting infrastructure for sandbox orchestration.

The platform enables developers to create sandboxes where AI agents can execute code, interact with filesystems, run commands, and perform various computational tasks in isolated environments. E2B supports code interpretation, file operations, process management, and custom template building.

# Recent Changes

**November 2, 2025** - Migrated from Vercel to Replit
- Updated Next.js dev and start scripts to bind to 0.0.0.0:5000 for Replit compatibility
- Configured workflow to run development server from apps/web directory
- Set up deployment configuration for autoscale deployment target
- All environment variables configured (E2B_API_KEY, NEXT_PUBLIC_SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY, MUX_TOKEN_ID, MUX_TOKEN_SECRET)
- pnpm workspace dependencies installed successfully

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Monorepo Structure

The project uses a pnpm workspace-based monorepo with the following main packages:

- **packages/js-sdk** - JavaScript/TypeScript SDK for sandbox interaction
- **packages/python-sdk** - Python SDK for sandbox interaction  
- **packages/cli** - Command-line interface for template and sandbox management
- **packages/connect-python** - Python Connect RPC client implementation
- **apps/web** - Next.js web application for documentation and dashboard

## SDK Architecture

### Language Support
Both JavaScript and Python SDKs provide equivalent functionality with async/sync APIs:
- JavaScript: Supports Node.js, browser, Deno, and Bun runtimes
- Python: Supports both sync and async patterns (separate modules for each)

### Core SDK Features
- **Sandbox Lifecycle**: Create, connect, pause, resume, and terminate sandboxes
- **Filesystem Operations**: Read, write, list, watch files and directories
- **Command Execution**: Run processes with streaming output support
- **Code Interpretation**: Built-in support for executing code snippets
- **Template System**: Custom sandbox templates with Dockerfile-based configuration
- **MCP Server Support**: Integration with Model Context Protocol servers

### Connection Management
- API-based communication using OpenAPI-generated clients
- gRPC-style Connect RPC protocol for real-time operations (via envd service)
- Configurable timeouts and keepalive mechanisms
- Support for proxy configuration
- Debug mode for local development

### Error Handling
Structured error hierarchy including:
- `SandboxError` - Base error class
- `TimeoutError` - Request/execution timeouts
- `AuthenticationError` - API key/token issues
- `NotFoundError` - Resource not found
- `RateLimitError` - API rate limiting
- `BuildError` - Template build failures

## CLI Architecture

Built with Commander.js, the CLI provides:
- **Authentication**: OAuth-based login flow with token management
- **Template Management**: Build, list, and deploy custom templates
- **Sandbox Operations**: Create, list, and kill sandboxes
- **Interactive Features**: Terminal connection to running sandboxes

Configuration stored in `~/.e2b/config.json` includes team settings and access tokens.

## Web Application Architecture

### Next.js Configuration
- App Router architecture
- MDX-based documentation with custom components
- Static site generation for documentation pages
- Dynamic SDK reference generation from source code
- Development server: Runs on port 5000, bound to 0.0.0.0 for Replit compatibility
- Production server: Configured for autoscale deployment with optimized build process

### Documentation System
- Markdown/MDX content in `apps/web/src/app/(docs)/docs/`
- Automated SDK reference generation via TypeDoc (JS) and custom Python scripts
- Navigation structure defined in route configuration files
- Search functionality using FlexSearch
- Dark mode with next-themes

### Build Pipeline
- Prebuild step generates SDK reference TOCs and routes
- GitHub Actions workflow for automated SDK reference updates
- Sentry integration for error tracking

## API Communication

### REST API
- OpenAPI-generated TypeScript/Python clients
- Endpoints for sandbox management, templates, and authentication
- Request timeout: 60 seconds default
- Base URL: `https://api.e2b.app` (configurable via environment)

### Envd Protocol
- Real-time communication with sandbox environments
- Connect RPC protocol over HTTP/2
- Streaming support for command output and file watching
- Compression support (gzip)

## Authentication & Authorization

Two authentication mechanisms:
1. **API Keys** (`E2B_API_KEY`) - For sandbox operations
2. **Access Tokens** (`E2B_ACCESS_TOKEN`) - For team/template management via CLI

Team-based access control with API keys scoped to teams.

## Template System

Templates define sandbox environments:
- Based on Dockerfiles or e2b.toml configuration
- Support for custom packages, startup commands, and environment variables
- Build process creates immutable template versions
- Aliases for versioning and easy reference
- CPU and memory allocation configuration

## Sandbox Lifecycle Management

- Default timeout: 300 seconds (configurable)
- Keepalive ping interval: 50 seconds
- Support for pausing/resuming for persistence
- Metadata tagging for tracking and organization
- Resource limits (CPU, memory)

## Development & Testing

- Vitest for JavaScript testing
- Pytest for Python testing
- Integration tests with actual sandbox creation
- Support for local envd development (debug mode)
- Changesets for versioning and changelog management

# External Dependencies

## Third-Party Services

- **Replit** - Web application hosting and deployment (migrated from Vercel on November 2, 2025)
- **Supabase** - Authentication backend (Edge Functions for user signup)
- **Sentry** - Error tracking and monitoring
- **Mux** - Video hosting for documentation
- **Loops.so** - Email contact management
- **Slack** - User signup notifications (via webhooks)

## Key NPM Packages

- **Next.js** - Web framework
- **MDX** - Documentation content
- **Framer Motion** - Animations
- **Radix UI** - Component primitives
- **TypeDoc** - SDK reference generation
- **OpenAPI TypeScript** - API client generation
- **Connect** - RPC protocol implementation
- **Commander** - CLI framework

## Python Packages

- **httpx/httpcore** - HTTP client for Connect RPC
- **protobuf** - Protocol buffer support
- **pytest** - Testing framework
- **poetry** - Dependency management

## Infrastructure Services

- **E2B API** (`https://api.e2b.app`) - Main API endpoint
- **Envd** - Sandbox environment daemon (internal)
- **Docker Hub** - MCP server images

## Development Tools

- **pnpm** - Package manager (workspace support)
- **TypeScript** - Type checking
- **ESLint** - Linting
- **Prettier** - Code formatting
- **Changesets** - Version management
- **Knip** - Dependency checking