Compiling & running all three cuda files

nbody-cpu.cu:
nvcc nbody-cpu.cu -o nbody-cpu
./nbody-cpu 10000

nbody-gpu.cu
nvcc nbody-gpu.cu -o nbody-gpu
./nbody-cpu 10000

nbody-optimized.cu
nvcc nbody-optimized.cu -o nbody-optim
./nbody-optim 10000