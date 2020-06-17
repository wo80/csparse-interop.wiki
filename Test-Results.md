Results for `benchmark.exe --test 2500 0.005`:

| Name      | real  | symmetric    | complex  | hermitian    |
|----------:|----------:|--------:|------------:|-----------:|
| Cholesky (CSparse.NET) |      - | 0.929s |       - |  1.164s |
| LU (CSparse.NET)       | 4.349s | 1.966s |  6.022s |  2.571s |
| QR (CSparse.NET)       | 5.378s | 5.439s | 10.947s | 10.809s |
| UMFPACK                | 0.676s | 0.414s |  1.388s |  1.022s |
| CHOLMOD                |      - | 0.238s |       - |  0.576s |
| SPQR                   | 2.971s | 3.027s |  9.256s |  9.224s |
| SuperLU                | 1.540s | 0.339s |  4.333s |  0.985s |
| PARDISO                | 0.331s | 0.105s |  0.645s |  0.272s |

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