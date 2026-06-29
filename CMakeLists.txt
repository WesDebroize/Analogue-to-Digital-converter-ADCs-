cmake_minimum_required(VERSION 4.2)
project(ADC_Coursework C)

set(CMAKE_C_STANDARD 99)

add_executable(ADC_Coursework main.c
        ADC.h
        io.h
        stats.h
)
