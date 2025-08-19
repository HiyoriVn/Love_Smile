cmake_minimum_required(VERSION 4.0)
project(Love_Smile)

set(CMAKE_CXX_STANDARD 20)

add_executable(Love_Smile main.cpp)

set(SFML_DIR "C:/Users/Admin/Documents/SFML-3.0.0/lib/cmake/SFML")

find_package(SFML 3 REQUIRED COMPONENTS Graphics Window System Audio)

target_link_libraries(Love_Smile PRIVATE
        SFML::Graphics
        SFML::Window
        SFML::System
        SFML::Audio
)
