Results for `benchmark.exe --test 2500 0.005`:

| Name      | real/symmetric  | real    | complex/hermitian  | complex    |
|----------:|----------:|--------:|------------:|-----------:|
| Cholesky (CSparse.NET) | 0.929s |      - |  1.164s |       - |
| LU (CSparse.NET)       | 1.966s | 4.349s |  2.571s |  6.022s |
| QR (CSparse.NET)       | 5.439s | 5.378s | 10.809s | 10.947s |
| UMFPACK                | 0.360s | 0.484s |  0.866s |  1.291s |
| CHOLMOD                | 0.199s |      - |  0.588s |       - |
| SPQR                   | 3.027s | 2.971s |  9.224s |  9.256s |
| SuperLU                | 0.290s | 1.064s |  0.832s |  3.082s |
| PARDISO                | 0.165s | 0.346s |  0.387s |  0.800s |

## CUDA

Results for `benchmark.exe --cuda`:
```
Running CUDA tests (Double) ... [N = 1000]

Testing CUDA Cholesky (symmetric)         0.208s  [GPU 0.017s]
Testing CUDA QR                           0.242s  [GPU 0.026s]
Testing CUDA QR (symmetric)               0.231s  [GPU 0.024s]

Running CUDA tests (Complex) ... [N = 1000]

Testing CUDA Cholesky (symmetric)         0.098s  [GPU 0.017s]
Testing CUDA QR                           0.390s  [GPU 0.026s]
Testing CUDA QR (symmetric)               0.358s  [GPU 0.025s]
```