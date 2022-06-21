* Add wrapper function for tests on two-factor model (like `gltmtest`).
* Add example in code for tests on two-factor model.
* Remove some redundancy in Hcalculation.cpp:
    * Change name form `L` to `sample_list` (to avoid confusion).
    * Create `sample_list` with dynamic length depending on the parameter `L`. First `sample_list = List::create(X((i-1),_))`, then write loop: `for (int j = 0; j < L; j++){sample_list.push_back(X(S(k,j),_))}`.
    * Call `htilde` via `h_tilde(L[perm(per,)])` and change `h_tilde` such that the input is a list. (Advantage: lists can have dynamic length. Then remove all functions all functions with suffix `_eq`.)
    * Merge `h` and `h_tilde` since we only consider symmetric kernels.



