cmake_minimum_required(VERSION 3.23)

project(pdf_convert)

add_executable(pdf_convert src/main.cpp)
target_compile_options(pdf_convert PRIVATE -Werror -Wall -Wextra -Wconversion -Wnarrowing -Wpedantic -Wno-sign-compare -Wno-unused-variable)
target_link_libraries(pdf_convert PRIVATE mupdf)