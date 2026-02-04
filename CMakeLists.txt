cmake_minimum_required(VERSION 3.14)
project(Algorithm VERSION 1.0.0 LANGUAGES CXX)

# -----------------------
# 全局设置
# -----------------------
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# 包含自定义模块
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")
include(ProjectSettings)      # 自定义设置
include(FindDependencies)     # 查找依赖库

# -----------------------
# 子目录
# -----------------------
add_subdirectory(libs)   # INTERFACE / header-only 库
add_subdirectory(core)   # 核心模块库
add_subdirectory(src)    # 可执行文件（main）
add_subdirectory(test)   # 测试

# -----------------------
# 全局编译选项
# -----------------------
# Debug / Release / RelWithDebInfo / MinSizeRel
add_compile_options(
        $<$<CONFIG:Debug>:-g -O0>
        $<$<CONFIG:Release>:-O3>
        $<$<CONFIG:RelWithDebInfo>:-O2 -g>
        $<$<CONFIG:MinSizeRel>:-Os>
)
# -----------------------
# 安装规则
# -----------------------
install(DIRECTORY include/ DESTINATION include)

# 如果需要库 / 可执行文件安装，可以在 core/libs 子目录里单独配置 install()

