add_library(core INTERFACE)
# 列出所有模块
set(MODULES
    add
    sub
    kmp
    # 添加其他模块...
)
#
foreach(MODULE ${MODULES})
    add_subdirectory(${MODULE})
endforeach()
target_link_libraries(core INTERFACE ${MODULES})

## 遍历所有模块并添加它们
#foreach(MODULE ${MODULES})
#    add_subdirectory(${MODULE})
#endforeach()

# core/CMakeLists.txt



