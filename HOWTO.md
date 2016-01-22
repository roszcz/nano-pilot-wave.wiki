LAMMPS installation on ubuntu as described on the official LAMMPS website.
Then run on multiple cores with something like:

`mpirun -np 5 lammps-daily -sf omp -pk omp 4 -in pilotwave.lamps`
