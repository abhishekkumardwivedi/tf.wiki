`f$ pip3 install tensorflow  
Collecting tensorflow  
  Downloading tensorflow-1.3.0-cp35-cp35m-manylinux1_x86_64.whl (43.1MB)  
    100% |████████████████████████████████| 43.1MB 19kB/s  
Collecting six>=1.10.0 (from tensorflow)  
  Downloading six-1.11.0-py2.py3-none-any.whl  
Collecting protobuf>=3.3.0 (from tensorflow)  
  Downloading protobuf-3.4.0-cp35-cp35m-manylinux1_x86_64.whl (6.2MB)  
    100% |████████████████████████████████| 6.2MB 164kB/s  
Collecting numpy>=1.11.0 (from tensorflow)  
  Downloading numpy-1.13.1-cp35-cp35m-manylinux1_x86_64.whl (16.9MB)  
    100% |████████████████████████████████| 16.9MB 68kB/s  
Collecting wheel>=0.26 (from tensorflow)  
  Downloading wheel-0.30.0-py2.py3-none-any.whl (49kB)  
    100% |████████████████████████████████| 51kB 832kB/s  
Collecting tensorflow-tensorboard<0.2.0,>=0.1.0 (from tensorflow)  
  Downloading tensorflow_tensorboard-0.1.6-py3-none-any.whl (2.2MB)  
    100% |████████████████████████████████| 2.2MB 421kB/s  
Collecting setuptools (from protobuf>=3.3.0->tensorflow)  
  Downloading setuptools-36.5.0-py2.py3-none-any.whl (478kB)  
    100% |████████████████████████████████| 481kB 702kB/s  
Collecting werkzeug>=0.11.10 (from tensorflow-tensorboard<0.2.0,>=0.1.0->tensorflow)  
  Downloading Werkzeug-0.12.2-py2.py3-none-any.whl (312kB)  
    100% |████████████████████████████████| 317kB 1.7MB/s  
Collecting html5lib==0.9999999 (from tensorflow-tensorboard<0.2.0,>=0.1.0->tensorflow)  
  Downloading html5lib-0.9999999.tar.gz (889kB)  
    100% |████████████████████████████████| 890kB 780kB/s  
Collecting markdown>=2.6.8 (from tensorflow-tensorboard<0.2.0,>=0.1.0->tensorflow)  
  Downloading Markdown-2.6.9.tar.gz (271kB)  
    100% |████████████████████████████████| 276kB 1.1MB/s  
Collecting bleach==1.5.0 (from tensorflow-tensorboard<0.2.0,>=0.1.0->tensorflow)  
  Downloading bleach-1.5.0-py2.py3-none-any.whl  
Building wheels for collected packages: html5lib, markdown  
  Running setup.py bdist_wheel for html5lib ... done  
  Stored in directory: /home/build/.cache/pip/wheels/6f/85/6c/56b8e1292c6214c4eb73b9dda50f53e8e977bf65989373c962  
  Running setup.py bdist_wheel for markdown ... done  
  Stored in directory: /home/build/.cache/pip/wheels/bf/46/10/c93e17ae86ae3b3a919c7b39dad3b5ccf09aeb066419e5c1e5  
Successfully built html5lib markdown  
Installing collected packages: six, setuptools, protobuf, numpy, wheel, werkzeug, html5lib, markdown, bleach, tensorflow-tensorboard, tensorflow  
Successfully installed bleach html5lib-0.999 markdown numpy protobuf setuptools-20.7.0 six-1.10.0 tensorflow tensorflow-tensorboard werkzeug wheel-0.29.0  
You are using pip version 8.1.1, however version 9.0.1 is available.  
You should consider upgrading via the 'pip install --upgrade pip' command.  `