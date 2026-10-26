Implement `/app/solver/solve.py`.

You are given sparse matrix instances describing a self-adjoint operator and must compute a certified spectral decomposition summary. Your output must include invariant checks, selected eigenpairs, residual certificates, and stability diagnostics.

The grader checks mathematical correctness from the output, not the implementation approach. Floating point approximations are acceptable only when all supplied residual and orthogonality conditions are satisfied.

Your solver must handle clustered eigenvalues, nontrivial nullspaces, and weighted inner products.

Time limit: 14400 seconds.
