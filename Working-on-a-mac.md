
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
The version of tensorflow didn't seem to be good for some of the examples...so here's how to upgrade that:

`pip install --ignore-installed --upgrade https://storage.googleapis.com/tensorflow/mac/cpu/tensorflow-1.0.1-py2-none-any.whl`


this is as close as I got. still getting an error on `chrome_hmm_cnn`:

`Traceback (most recent call last):
  File "chrom_hmm_cnn.py", line 569, in <module>
    run() 
  File "chrom_hmm_cnn.py", line 43, in run
    make_small_model(args)
  File "chrom_hmm_cnn.py", line 67, in make_small_model
    model = build_small_chrom_label(args)
  File "chrom_hmm_cnn.py", line 132, in build_small_chrom_label
    model.compile(loss='categorical_crossentropy', optimizer=adamo, metrics=my_metrics)
  File "/Users/yossiprivate/anaconda2/envs/p2/lib/python2.7/site-packages/keras/models.py", line 766, in compile
    **kwargs)
  File "/Users/yossiprivate/anaconda2/envs/p2/lib/python2.7/site-packages/keras/engine/training.py", line 956, in compile
    metric_result = masked_metric_fn(y_true, y_pred, mask=masks[i])
  File "/Users/yossiprivate/anaconda2/envs/p2/lib/python2.7/site-packages/keras/engine/training.py", line 489, in masked
    return K.mean(score_array)
  File "/Users/yossiprivate/anaconda2/envs/p2/lib/python2.7/site-packages/keras/backend/tensorflow_backend.py", line 1120, in mean
    axis = _normalize_axis(axis, ndim(x))
  File "/Users/yossiprivate/anaconda2/envs/p2/lib/python2.7/site-packages/keras/backend/tensorflow_backend.py", line 437, in ndim
    dims = x.get_shape()._dims
AttributeError: 'dict' object has no attribute 'get_shape'
`