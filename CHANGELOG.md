# Changelog

All notable changes to SwiftAgentKitUIDemo will be documented in this file.

## Unreleased

### Changed
- Bumped the Swift AI stack to SwiftAgentKitUI 0.3.0-alpha.5, SwiftAgentKit 0.3.0-alpha.10, and LLMProviderKit 0.1.0-alpha.6 — adds observer teardown on view disappear and cancel-not-rendered-as-error. App builds clean (`BUILD SUCCEEDED`) against the new stack.
- Bumped the Swift AI stack to SwiftAgentKitUI 0.3.0-alpha.4, SwiftAgentKit 0.3.0-alpha.9, and LLMProviderKit 0.1.0-alpha.6 — adds streaming-with-tools (unified `run`/`runStreaming` loop). App builds clean (`BUILD SUCCEEDED`) against the new stack.
- Bumped the Swift AI stack to SwiftAgentKitUI 0.3.0-alpha.3, SwiftAgentKit 0.3.0-alpha.8, and LLMProviderKit 0.1.0-alpha.6 (provider fixes, latest curated models, MCP hardening, tool confirmation gating, trim/plan fixes). App builds clean against the new stack.

### Documentation
- Added a changelog and explicit MIT license file for public release hygiene.

## 0.1.0-alpha - 2026-07-06

### Added
- macOS demo app integrating SwiftAgentKitUI, SwiftAgentKit, and LLMProviderKit.
- Provider picker, model selection, API-key configuration, tool toggle, chat UI, and event timeline.
