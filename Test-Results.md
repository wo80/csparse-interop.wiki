Results for `benchmark.exe --test 2500 0.005`:

| Name      | real  | symmetric    | complex  | hermitian    |
|----------:|----------:|--------:|------------:|-----------:|
| Cholesky (CSparse.NET) |      - | 0.793s |       - |  1.006s |
| LU (CSparse.NET)       | 3.438s | 1.604s |  4.846s |  2.435s |
| QR (CSparse.NET)       | 4.419s |      - |  9.034s |      - |
| Cholesky (CXSparse)    |      - | 0.302s |       - |  0.770s |
| LU (CXSparse)          | 1.906s | 0.854s |  4.056s |  1.773s |
| QR (CXSparse)          | 3.177s |      - |  8.262s |      -  |
| UMFPACK                | 0.464s | 0.359s |  0.989s |  0.919s |
| CHOLMOD                |      - | 0.189s |       - |  0.413s |
| SPQR                   | 2.265s |      - |  7.699s |      -  |
| SuperLU                | 0.770s | 0.260s |  2.272s |  0.741s |
| PARDISO                | 0.343s | 0.094s |  0.390s |  0.216s |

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