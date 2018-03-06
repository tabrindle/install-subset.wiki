Case Studies:

```
tabrindle-mbp:envinfo tabrindle$ bench "rm -rf node_modules/ && subset install dependencies"
benchmarking rm -rf node_modules/ && subset install dependencies
time                 1.744 s    (1.353 s .. 2.331 s)
                     0.984 R²   (0.978 R² .. 1.000 R²)
mean                 1.642 s    (1.574 s .. 1.769 s)
std dev              110.5 ms   (0.0 s .. 112.8 ms)
variance introduced by outliers: 20% (moderately inflated)

tabrindle-mbp:envinfo tabrindle$ bench "rm -rf node_modules/ && yarn"
benchmarking rm -rf node_modules/ && yarn
time                 3.518 s    (-2.934 s .. 7.923 s)
                     0.668 R²   (0.103 R² .. 1.000 R²)
mean                 7.267 s    (6.876 s .. 7.571 s)
std dev              469.0 ms   (0.0 s .. 525.9 ms)
variance introduced by outliers: 19% (moderately inflated)
```