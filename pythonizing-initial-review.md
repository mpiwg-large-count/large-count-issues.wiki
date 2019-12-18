# Pythonizing initial review: Q4 2019

As of December 11, 2019, the Pythonizing group:

1. Finished Pythonizing the entire MPI doc (on the `mpi-4.x` branch)
1. Finished a 1st pass checking for correctness of the results

It is now time to ask the chapter committees to review our work.  We are asking you to check four things as compared to the `mpi-4.x` branch HEAD:

1. We Pythonized the bindings correctly (without embiggening): the generated PDF contains correct bindings
    * You'll want to `make clean; make cleandoc` (or `make 3cleandoc` to explicitly build the Pythonized doc without embiggening)
1. We didn't accidentally delete anything
1. We didn't accidentally add anything
1. We didn't accidentally edit anything
1. We embiggened parameters correctly
    * You'll want to `make clean; make 4cleandoc` to explicitly build with Pythonization and embiggening

Note that there _are_ acceptable LaTeX rendering differences between the `mpi-4.x` HEAD and the result of this work.  [See these slides](https://docs.google.com/presentation/d/1QZyh6TbjDMu7mEcNqBFfe9fFOltaCtxgZ2ZODzdtDpI/edit) (presented at the Dec 2019 MPI Forum physical meeting) for the types of differences you can expect to see.

The slides also mention a tool you can use to help compare the LaTeX from the `mpi-4.x` HEAD to the Python-generated LaTeX on our pull request -- [[see this wiki page for instructions|pythonizing-regression]].  This tool can _greatly_ simplify your correctness check.

Once you have completed your check:

* If you have any corrections to make, please feel free to add git commits to this PR with the fixes.
* Alternatively, you can email us with your corrections.
* After that, please fill in an "X" in the corresponding row/column [in this Google sheet](https://docs.google.com/spreadsheets/d/1qPAREYgeuSCMtU-EQniDilrHIYb8W0-f6Qzjp-UtnH8/edit?folder=1_LOwR_QeX_bwIe_eptiy0OxWaOvPQ8W8#gid=0) indicating that you have completed your review.

***NOTE:*** Jeff said in the ABQ MPI Forum meeting that chapter committees would be committing `approvals.json` and pull-requesting it back to the repo to indicate that you had completed your review.  That has now changed.  We later decided that it would be significantly easier to just mark off [in the Google sheet](https://docs.google.com/spreadsheets/d/1qPAREYgeuSCMtU-EQniDilrHIYb8W0-f6Qzjp-UtnH8/edit?folder=1_LOwR_QeX_bwIe_eptiy0OxWaOvPQ8W8#gid=0) that you have completed your review.