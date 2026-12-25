# Tessellate-Modding

The source repository for Tessellate's modding documentation.

The wiki documents the modding systems currently implemented in Tessellate: package discovery and permissions, the LuaKT runtime and engine APIs, settings registration, worldgen, addon hooks, audio, dynamic content registration, and application-side extension points. It distinguishes script-level APIs from Kotlin integration points.

## Aizo

Tessellate's documentation can use TingleDoculate's HTMD color tags: <color="FF00FF">Aizo</color>.

## Documentation

- `docs/` contains the Markdown source for the wiki.
- `tingledoculate.toml` configures the documentation site.
- `site/` is generated output and is not committed.

## Build the documentation

Requires Python 3.11 or newer.

Install [TingleDoculate](https://github.com/alert-bake/TingleDoculate), the standalone static-site generator:

~~~sh
python -m pip install "git+https://github.com/alert-bake/TingleDoculate.git"
tingledoculate build
~~~

Preview locally:

~~~sh
tingledoculate serve
~~~

TingleDoculate's source code, tests, usage guide, and issue tracker live in its [own repository](https://github.com/alert-bake/TingleDoculate).

The published modding wiki is available at:
https://tessellateengine.github.io/Tessellate-Modding/
