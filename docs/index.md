# Tessellate Modding Documentation

<color="00FF00">Welcome, {{Reader.Name}}.</color>

This is the implementation-led reference for writing LuaKT mods for Tessellate.

## Start here

- [Making Your First Mod](getting-started/index.md): create a package, manifest, script, and least-privilege permission request.
- [Mod Packages and Permissions](mod-packages/index.md): package formats, manifest fields, capabilities, Reach × Tier, targeted addon grants, and consent.
- [Capability Reference](capabilities/index.md): registered capability identifiers, reach, and consent tiers.
- [LuaKT Modding API](lua-j/index.md): runtime model, globals, callbacks, and the complete script-facing API index.
- [Settings API](settings/index.md): register settings, query them, mutate owned definitions, and use strike-through.
- [Worldgen API](worldgen/index.md): passes, stages, writers, ordering, budgets, and queries.
- [Addon and Hook API](addons/index.md): target-bound grants, hook declarations, interception, and safeguards.
- [Audio Modding API](audio/index.md): playback, registration, spatial audio, and engine audio controls.
- [Mod File Reference](file-reference/index.md): files the scanner and runtime actually use.
- [Adding an Item](content/items/index.md): register persistent dynamic content from Lua.
- [Custom Command API](custom-commands/index.md): application-side Kotlin command extension points.

## Source revision

The engine-facing reference was checked against Tessellate source commit [`a3d13be`](https://github.com/TessellateEngine/Tessellate/commit/a3d13beed85568cc6196e7d21324f4b680a0d866) (2026-12-24). The documentation is not a promise that every API is permanently stable. When implementation changes, update the docs from source.

The legacy capitalized Lua namespaces (`Settings`, `Commands`, `Player`, `World`, `Renderer`, and `System`) and the old `permissions.yml` / source-inspection permission flow were removed in TDD-035b. Current script APIs are lowercase and use invocation-time capability checks.

## Contributing

Add Markdown files under `docs/`. Directories become navigation groups and Markdown files become pages. The site is built with [TingleDoculate](https://github.com/alert-bake/TingleDoculate).

From the repository root:

~~~sh
python -m pip install "git+https://github.com/alert-bake/TingleDoculate.git"
tingledoculate build
tingledoculate serve
~~~
