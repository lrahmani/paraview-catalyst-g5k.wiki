```bash
$ ssh -X rennes
$ ssh -X parasilo-2
$ tar -xzvf /home/lrahmani/packages/ParaView-5.0.0-Qt4-OpenGL2-MPI-Linux-64bit.tar.gz
$ cd ParaView-5.0.0-Qt4-OpenGL2-MPI-Linux-64bit
$ apt-get update && apt-get install libxrender1 libfontconfig1 xorg xauth
# Need to set OpenGL path before running client
$ ./bin/paraview
```
Note: base image [here](https://github.com/lrahmani/paraview-catalyst-g5k/blob/master/recipe/paraview-g5k.yaml)