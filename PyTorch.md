# "TypeError: expected np.ndarray (got numpy.ndarray)"

* downgrade numpy:  pip uninstall numpy (twice)
* install numpy:  pip install numpy==1.26.0
* check the version of torch & torchvision:  torch==2.4.1, torchvision==0.19.1