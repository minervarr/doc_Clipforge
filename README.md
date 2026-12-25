# SPLIT LAYOUT (2026-12-25)

This project was split into three independent repositories, siblings in one folder:
`src_Clipforge` (code, CMake, packaging, profiles/, templates/), `doc_Clipforge` (this repo) and `test_Clipforge` (tests + root CMakeLists).

| Old path (monolith `clipforge/`)          | New location                                   |
|-------------------------------------------|------------------------------------------------|
| core/ store/ engine/ watch/ gui/ tools/   | src_Clipforge/ (same names)                    |
| templates/ profiles/ packaging/           | src_Clipforge/ (same names)                    |
| CMakeLists.txt                            | src_Clipforge/CMakeLists.txt (no tests); test_Clipforge/CMakeLists.txt builds all and registers the 8 tests |
| tests/                                    | test_Clipforge/tests/                          |
| docs/*.tex, docs/manual/                  | doc_Clipforge/ (*.tex and manual/ at the root) |
| README.md, CLAUDE.md                      | doc_Clipforge/                                 |
| ../Vk_Canvas_Lb_LAW, ../vulkan_font_engine | git submodules of src_Clipforge: third_party/src_VkCanvasLbLaw, third_party/src_VulkanFontEngine (audio_recorder: sibling ../src_AudioRecorder, variable CLIPFORGE_RECORDER_DIR, not a submodule) |

Build and test: `cmake -S test_Clipforge -B build -G Ninja && cmake --build build && ctest --test-dir build`
(add `-DCLIPFORGE_RECORDER_DIR=/path/to/src_AudioRecorder` for the built-in engine and the GUI). The text below is the historical original; its paths refer to the monolith.

# Clipforge
