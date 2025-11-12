cmake_minimum_required(VERSION 3.10)
project(Sem8)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)



# Добавляем исполняемый файл
add_executable(app main.cpp)
add_executable(list listing.cpp)

