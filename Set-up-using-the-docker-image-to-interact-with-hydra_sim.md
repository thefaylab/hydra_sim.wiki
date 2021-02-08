As a workaround to problems getting ADMB to compile executables (likely a conflict between ADMB and the version of C++ compiler in Rtools), @gavinfay built a docker image with ADMB 12.2 and the hydra_sim repo installed. 

https://hub.docker.com/r/gfay/hydra

***

1. Download [docker desktop](https://www.docker.com/products/docker-desktop)
    - For UMassD folks, will likely need to do this on your localadmin account.
    - When prompted to install linux, do so. Restart computer.

2. Once installed, will be able to do:
   - docker pull gfay/hydra #(pulls the image to your local machine)
   - docker run -it gfay/hydra #(creates a container based on the image and gives you access via the terminal)
   - Once in, try typing 'admb' to get the admb help![admb help](https://github.com/thefaylab/hydra_sim/blob/master/docker-help-images/docker-help-1.png)
   - The hydra_sim repo is in the root directory. For example, type 'cd ~/hydra_sim' then 'git pull'.![git pull example](https://github.com/thefaylab/hydra_sim/blob/master/docker-help-images/docker-help-2.JPG)
   - You can also try building the ADMB simple example by typing 'cd admb/examples/admb/simple' then 'admb 
simple'.![simple admb example helper](https://github.com/thefaylab/hydra_sim/blob/master/docker-help-images/docker-help-3.png)

