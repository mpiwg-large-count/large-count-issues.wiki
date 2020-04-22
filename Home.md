# MPI BigCount

![MPI Working Group for Large Counts](mpiwg-bigcount.jpeg)

As of Q4 2019, this WG is working on two main issues for MPI-4.0 and beyond (this work does not apply to MPI-3.x or earlier):

1. Python-izing the MPI bindings in the LaTeX.
    * I.e., converting the raw LaTeX for the C, `mpif.h`, `use mpi`, and `use mpi_f08` bindings embedded all throughout the `.tex` files for the MPI standard to be small blocks of Python (which then, in turn, generate the required LaTeX).
    * [See the description on this pull request](https://github.com/mpiwg-large-count/mpi-standard/pull/2) for more of an explanation.
1. Embiggening the "count" parameters.
    * One goal, for example, is to be able to pass more than 2GB (i.e., INT_MAX) as the "count" parameter in a single call to `MPI_Send()`.

## Pythonizing instructions for chapter authors

If you are a chapter author or are otherwise editing the LaTeX of the MPI Standard, [see this wiki page](pythonizing.md) for instructions on how to write/edit bindings in the LaTeX source code.

## Working Group Meetings

Meetings are held weekly on Wednesdays, from 9-10am US Eastern time.  Anyone can join the meeting [by viewing the connection information on this wiki page](https://github.com/mpiwg-large-count/mpi-standard/wiki/Weekly-Large-Count-WG-meetings).  To prevent spam and bots from joining our meetings, access to this wiki page is restricted.  Please [see this wiki page](https://github.com/mpi-forum/mpi-issues/wiki/Access-to-the-MPI-Forum-private-repository) to get access.

### Notes / minutes

* [2020-04-22 minutes](2020-04-22)

* 2019-11-13 MPI Forum Virtual meeting
    * [Pythonizing slides](https://docs.google.com/presentation/d/1dcyTuX4My-M9lwL9g2zEqAKuFQuL3dulCfN44YngLgM/edit)
    * [Embiggening slides](https://docs.google.com/presentation/d/13X_4moTKxIHB0YJI-bBlJ5V3bF2WywB1DfOOvSzH8Cc/edit)
* [2019-10-16 minutes](2019-10-16)
* [2019-10-09 minutes](2019-10-09)
