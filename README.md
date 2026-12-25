# SPLIT LAYOUT (2026-12-25)

This project was split into three independent repositories, siblings in one folder:
`src-clipforge` (code, CMake, packaging, profiles/, templates/), `doc-clipforge` (this repo) and `test-clipforge` (tests + root CMakeLists).

| Old path (monolith `clipforge/`)          | New location                                   |
|-------------------------------------------|------------------------------------------------|
| core/ store/ engine/ watch/ gui/ tools/   | src-clipforge/ (same names)                    |
| templates/ profiles/ packaging/           | src-clipforge/ (same names)                    |
| CMakeLists.txt                            | src-clipforge/CMakeLists.txt (no tests); test-clipforge/CMakeLists.txt builds all and registers the 8 tests |
| tests/                                    | test-clipforge/tests/                          |
| docs/*.tex, docs/manual/                  | doc-clipforge/ (*.tex and manual/ at the root) |
| README.md, CLAUDE.md                      | doc-clipforge/                                 |
| ../Vk_Canvas_Lb_LAW, ../vulkan_font_engine | git submodules of src-clipforge: third_party/src-vulkan-canvas-engine, third_party/src-vulkan-font-engine (audio_recorder: sibling ../src-audio-recorder, variable CLIPFORGE_RECORDER_DIR, not a submodule) |

Build and test: `cmake -S test-clipforge -B build -G Ninja && cmake --build build && ctest --test-dir build`
(add `-DCLIPFORGE_RECORDER_DIR=/path/to/src-audio-recorder` for the built-in engine and the GUI). The text below is the historical original; its paths refer to the monolith.

# Clipforge
