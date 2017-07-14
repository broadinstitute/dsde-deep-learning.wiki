
Setup keras with Anaconda on OSX

First install Anaconda:

https://docs.continuum.io/anaconda/install/mac-os

add the anaconda/bin path to your $PATH environment variable.

Now create a virtual environment with conda (you can replace p2 with the name you want-- it is good to be pithy with your environment name as you will have to type it every time you want to enter it):

`conda create --name p2 python`

Enter your newly created environment (once you have your environment setup this is the only command you will need to get everything loaded):

`source activate p2`

Install all the packages you want! Press y at the prompts.

`conda install -c conda-forge keras=2.0.2`

`conda install -c bioconda pyvcf=0.6.8.dev0`

`conda install -c bioconda pysam`

`conda install -c anaconda biopython=1.68`

`conda install matplotlib`

`conda install scikit-learn`

`conda install pillow`

`conda install -c https://conda.anaconda.org/menpo opencv3`

`conda install theano`

configure theano for 32 bit (since your machine is probably 64, but many of the examples are actually 32)

`echo -e "\n[global]\nfloatX=float32\ndevice=gpu\n[mode]=FAST_RUN\n\n[nvcc]\nfastmath=True\n\n[cuda]\nroot=/usr/local/cuda" >> ~/.theanorc
`

