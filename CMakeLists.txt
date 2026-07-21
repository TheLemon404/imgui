
add_library(imgui STATIC
 backends/imgui_impl_wgpu.h
 backends/imgui_impl_wgpu.cpp
 backends/imgui_impl_sdl3.h
 backends/imgui_impl_sdl3.cpp

 # Bonus to add some C++ specific features (the core ImGUi is a C library)
 misc/cpp/imgui_stdlib.h
 misc/cpp/imgui_stdlib.cpp

 # The core ImGui files
 imconfig.h
 imgui.h
 imgui_demo.cpp
 imgui.cpp
 imgui_draw.cpp
 imgui_internal.h
 imgui_tables.cpp
 imgui_widgets.cpp
 imstb_rectpack.h
 imstb_textedit.h
 imstb_truetype.h
)

target_include_directories(imgui PUBLIC . misc/cpp)
target_link_libraries(imgui PRIVATE webgpu SDL3::SDL3)
