# SPLIT LAYOUT (2026-12-25)

This project was split into three independent repositories, siblings in one folder:
`src_Clipforge` (code, CMake, packaging, profiles/, templates/), `doc_Clipforge` (this repo) and `test_Clipforge` (tests + root CMakeLists).

| Old path (monolith `clipforge/`)          | New location                                   |
|-------------------------------------------|------------------------------------------------|
| core/ store/ engine/ watch/ gui/           | src_Clipforge/ (same names; `core/` is a module, not a wrapper) |
| tools/ (CLI, stub engine, cf_analyze)     | test_Clipforge/tools/ (moved 2026-12-26)       |
| templates/ profiles/                      | src_Clipforge/ (same names)                    |
| packaging/ (PKGBUILD, .desktop)           | test_Clipforge/packaging/                      |
| CMakeLists.txt                            | src_Clipforge/CMakeLists.txt (no tests); test_Clipforge/CMakeLists.txt builds all and registers the 8 tests |
| tests/                                    | test_Clipforge/tests/                          |
| docs/*.tex, docs/manual/                  | doc_Clipforge/ (*.tex and manual/ at the root) |
| README.md, CLAUDE.md                      | doc_Clipforge/                                 |
| ../Vk_Canvas_Lb_LAW, ../vulkan_font_engine | git submodules of src_Clipforge (re-registered 2026-12-26 under these names): third_party/src_VkCanvasLbLaw, third_party/src_VulkanFontEngine (audio_recorder: sibling ../src_AudioRecorder, variable CLIPFORGE_RECORDER_DIR, not a submodule) |

Build and test: `cmake -S test_Clipforge -B build -G Ninja && cmake --build build && ctest --test-dir build`
(add `-DCLIPFORGE_RECORDER_DIR=/path/to/src_AudioRecorder` for the built-in engine and the GUI). The text below is the historical original; its paths refer to the monolith.

# Clipforge

Local, offline Linux app (C++17, Vulkan UI) that organizes, records, catalogues and curates multi-take audio clips and exports a deterministic manifest. Generic: the Spanish clock and the singer demo are templates (data), never special cases.

- Use `git_wrapper`, never plain `git`. Docs are `.tex` (`docs/`), no rendering needed. Read `docs/roadmap.tex` first and update it as work lands.
- Fidelity rule: masters are never altered; every alteration is labeled ALTERED; bit-exact only if LOST_BYTES == 0 and BAD_PACKETS == 0.
- Layout: `core/` pure logic, `store/` SQLite, `engine/` AudioEngine (builtin over `../audio_recorder`, process engines over JSON lines), `watch/`, `gui/` (`app_model` is headless and tested; `clipforge_view` only draws), `tools/` CLI and stub engine, `templates/`, `profiles/`.
- Build: cmake; GUI needs `../audio_recorder` (built-in engine; its framework/vk_canvas incl. app_shell/, and framework/vulkan_font_engine) and `slangc`; text is Sharp RasterFont, frames on demand. Tests: `ctest` (8 suites). GUI screens can be opened with `CLIPFORGE_SCREEN=<Name>`; `CLIPFORGE_ROOT`/`CLIPFORGE_DATA` set the library and shipped data.
