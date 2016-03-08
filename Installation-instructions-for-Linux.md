After you have the necessary pre-requisites, edit the following parameters:

- Open **src/Makevars** and change **AF_PATH** to the right location
- Change **AFCL** to 1 if you are using OpenCL

### Linux

If you built ArrayFire with CUDA support, you may want to run the following command before installing ArrayFire package:

```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda/nvvm/lib64
```
You can also put this in your `~/.bashrc` so you will not need to run the command again.

- To install the package as root, do the following
  - `cd` to the directory containing of arrayfire-r
  - `sudo R CMD INSTALL arrayfire-r`

- To install the packages for the local user do the following
  - Create `R_libs` in your home directory: `mkdir ~/R_libs`
  - Add `export R_LIBS=~/R_libs` to your **.bashrc**
  - You may need to do **source ~/.bashrc** if you are in the same session
  - Run `R CMD INSTALL arrayfire-r` from the directory containing arrayfire-r

You should be good to go now!