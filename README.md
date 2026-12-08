# GPU-Accelerated-Image-Processing-Using-CUDA-C-
## Project Overview

This project demonstrates how NVIDIA CUDA can accelerate common image-processing operations using GPU parallel computing.

The project implements image-processing algorithms using CUDA C++ and compares their performance with CPU-based implementations.

## Objectives

Understand GPU-based parallel image processing.

Implement image-processing operations using CUDA kernels.

Compare CPU and GPU execution times.

Explore CUDA threads, blocks, grids, and memory management.

Analyze the performance benefits of GPU acceleration.

## Features

RGB to Grayscale Conversion

Gaussian Blur

Sobel Edge Detection

Image Sharpening

CPU and GPU Performance Comparison

CUDA Event-Based Execution Timing

## Technologies Used

C++

NVIDIA CUDA

OpenCV

NVIDIA GPU

Makefile

Git and GitHub

## Project Architecture

The application follows this processing workflow:

Load the input image.

Process the image using the CPU implementation.

Transfer image data to GPU memory.

Execute the selected CUDA kernel.

Copy the processed image back to the CPU.

Save the output image.

Compare CPU and GPU execution times.

## Project Structure
```
GPU-Accelerated-Image-Processing-Using-CUDA-C-/
├── include/
│   └── image_processor.cuh
├── src/
│   ├── main.cpp
│   └── image_processor.cu
├── data/
├── results/
├── benchmarks/
├── docs/
├── tests/
├── Makefile
├── README.md
└── .gitignore
```
## Build and Run

Prerequisites

NVIDIA CUDA Toolkit

CUDA-compatible NVIDIA GPU

C++ compiler

OpenCV development libraries

GNU Make

Build
```
make
```
Run
```
./image_processor --input data/input.jpg --filter grayscale --output results/output.jpg
```
Other supported filters:
```
grayscale
blur
sobel
sharpen
```
Note: Update the commands if the executable name or command-line options in the final source code differ.

## Performance Analysis

The project compares CPU and GPU execution times for image-processing operations.

The benchmark results will help demonstrate how CUDA parallelism improves processing performance for suitable image workloads.

Actual performance measurements will be added after testing.

## Expected Learning Outcomes

Practical understanding of CUDA programming.

Experience developing parallel GPU algorithms.

Understanding of GPU memory management.

Knowledge of image convolution and edge detection.

Ability to measure and compare CPU and GPU performance.

## Future Enhancements

Support for larger image datasets.

Additional image-processing filters.

Optimization using shared memory.

Detailed performance benchmarking.

Support for batch image processing.

Project: GPU-Accelerated Image Processing Using CUDA C++

Language: C++ / CUDA

Repository: GitHub
