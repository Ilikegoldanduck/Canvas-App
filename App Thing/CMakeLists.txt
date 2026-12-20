# Add source to this project's executable (WIN32 hides the console window).
add_executable (CMakeProject1 WIN32 "App Thing.cpp" "App Thing.h" "functions.h" "Canvas.cpp" "Gui.cpp" "drawTabGui.cpp")

# Keep standard int main() working under the WIN32 subsystem
if (MSVC)
  set_target_properties(CMakeProject1 PROPERTIES LINK_FLAGS "/ENTRY:mainCRTStartup")
endif()

if (CMAKE_VERSION VERSION_GREATER 3.12)
  set_property(TARGET CMakeProject1 PROPERTY CXX_STANDARD 20)
endif()

target_link_libraries(CMakeProject1 PRIVATE SDL3::SDL3 SDL3_ttf::SDL3_ttf)
