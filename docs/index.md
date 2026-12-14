# Tessellate Modding Documentation

<color="00FF00">Welcome to the Tessellate modding documentation.</color>

This wiki documents the modding surface currently implemented in Tessellate:

- [Mod Packages and Permissions](mod-packages/index.md): package formats, manifests, script discovery, dependencies, capabilities, and consent.
- [LuaKT Modding API](lua-j/index.md): sandbox, lifecycle callbacks, lowercase engine APIs, legacy APIs, settings, scratchpads, and dynamic content.
- [TESSELLATE Custom Command API](custom-commands/index.md): JSON command definitions and the Kotlin command extension interface.

The documentation is implementation-led. It distinguishes APIs mod authors can use today from application-side extension points and features that do not exist yet.

## Documentation status

The engine API is under active development. Reference pages link to the Tessellate source revision they were checked against. If the implementation changes, update the docs from source rather than assuming old examples still work.

The current pages were checked against Tessellate commit [`d24c397`](https://github.com/alert-bake/Tessellate/commit/d24c39778bc040f1d21ba4a9f7e489e0aaf2f121).

## Contributing documentation

Add Markdown files under `docs/`. Directories become navigation groups, and Markdown files become pages.

This wiki is built with [TingleDoculate](https://github.com/alert-bake/TingleDoculate), a separate static documentation generator. Install it and run `tingledoculate build` from the repository root to generate the site.
