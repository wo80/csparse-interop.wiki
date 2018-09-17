```
Running tests (Double) ... [N = 1000]

Testing CSparse.NET Cholesky (symmetric)  0.137s
Testing CSparse.NET LU                    0.567s
Testing CSparse.NET LU (symmetric)        0.262s
Testing CSparse.NET QR                    0.436s
Testing CSparse.NET QR (symmetric)        0.384s
Testing UMFPACK                           0.094s
Testing UMFPACK (symmetric)               0.052s
Testing CHOLMOD (symmetric)               0.030s
Testing SPQR                              0.268s
Testing SPQR (symmetric)                  0.248s
Testing SuperLU                           0.089s
Testing SuperLU (symmetric)               0.049s
Testing PARDISO                           0.078s
Testing PARDISO (symmetric)               0.026s
Testing ARPACK                            0.008s
Testing FEAST                             0.083s

Running tests (Complex) ... [N = 1000]

Testing CSparse.NET Cholesky (symmetric)  0.163s
Testing CSparse.NET LU                    0.669s
Testing CSparse.NET LU (symmetric)        0.333s
Testing CSparse.NET QR                    0.941s
Testing CSparse.NET QR (symmetric)        0.846s
Testing UMFPACK                           0.223s
Testing UMFPACK (symmetric)               0.138s
Testing CHOLMOD (symmetric)               0.074s
Testing SPQR                              0.850s
Testing SPQR (symmetric)                  0.783s
Testing SuperLU                           0.247s
Testing SuperLU (symmetric)               0.128s
Testing PARDISO                           0.089s
Testing PARDISO (symmetric)               0.060s
Testing ARPACK                            0.017s
Testing FEAST                             0.192s
```

```
Running CUDA tests (Double) ... [N = 1000]

Testing CUDA Cholesky (symmetric)         0.208s
   GPU factorization time:                0.017s
Testing CUDA QR                           0.242s
   GPU factorization time:                0.026s
Testing CUDA QR (symmetric)               0.231s
   GPU factorization time:                0.024s

Running CUDA tests (Complex) ... [N = 1000]

Testing CUDA Cholesky (symmetric)         0.098s
   GPU factorization time:                0.017s
Testing CUDA QR                           0.390s
   GPU factorization time:                0.026s
Testing CUDA QR (symmetric)               0.358s
   GPU factorization time:                0.025s
```