## Setup

`Download NDK -> https://developer.android.com/ndk/index.html`  
`export NDK_ROOT=/absolute/path/to/NDK/android-ndk-rxxx/`  
  
### Download graphs  
`mkdir -p ~/graphs`  
`curl -o ~/graphs/inception.zip \`  
 `https://storage.googleapis.com/download.tensorflow.org/models/inception5h.zip \`  
 `&& unzip ~/graphs/inception.zip -d ~/graphs/inception`  
  
### Compile library  
  
`tensorflow/contrib/makefile/download_dependencies.sh`  
`tensorflow/contrib/makefile/compile_android_protobuf.sh -c`  
`make -f tensorflow/contrib/makefile/Makefile TARGET=ANDROID`  
  
### Run the benchmark  
By pushing both the benchmark and the graph file to your attached Android device:  
  
`adb push ~/graphs/inception/tensorflow_inception_graph.pb /data/local/tmp/`  
`adb push tensorflow/contrib/makefile/gen/bin/benchmark /data/local/tmp/`  
`adb shell '/data/local/tmp/benchmark \`  
 `--graph=/data/local/tmp/tensorflow_inception_graph.pb \`  
 `--input_layer="input:0" \`  
 `--input_layer_shape="1,224,224,3" \`  
 `--input_layer_type="float" \`  
 `--output_layer="output:0"`  
`'`  
  
## Reference  
https://github.com/tensorflow/tensorflow/tree/master/tensorflow/contrib/makefile  