cmake_minimum_required(VERSION 4.0)
project(proyecto_programacion_ii)

set(CMAKE_CXX_STANDARD 26)

add_executable(proyecto_programacion_ii main.cpp
        includes/Persona.h
        src/Persona.cpp)
