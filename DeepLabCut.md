[Official webpage](http://www.mousemotorlab.org/deeplabcut)
[GitHub] (https://github.com/DeepLabCut/DeepLabCut)

# Install Python 3.6/3.7 in Ubuntu 20.04
DeepLabCut requires Tensorflow<=1.13.1, which only works in Python 3.7

To install Python 3.7 in Ubuntu 20.04,

```
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt-get update
sudo apt-get install python3.7
```

# Virtual Environment
```
virtualenv --system-site-packages -p python3.7 ~/venv
```

# TensorFlow==1.13.1
```
pip install --upgrade pip
pip install --upgrade tensorflow
```

# Install DeepLabCut
```
pip install deeplabcut
```
