LAMMPS installation on ubuntu as described on the official LAMMPS website.
Then run on multiple cores with something like:

`mpirun -np 5 lammps-daily -sf omp -pk omp 4 -in pilotwave.lamps`


To create a from-image movie in ubuntu with ffmpeg

`ffmpeg -framerate 25 -i fullerenium.%05d.ppm -c:v libx264 -profile:v high -crf 20 -pix_fmt yuv420p -vf scale=1020:-2  trj_01.mp4`