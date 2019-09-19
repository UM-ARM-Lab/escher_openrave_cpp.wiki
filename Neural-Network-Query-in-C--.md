# frugally-deep

frugally-deep is a header-only tool which enable the user to query a keras-trained model in C++. It is very easy to setup. However, it does not support batch query, so it is slower than tensorflow C++ api when batch query is possible.

1. Get the *.h5 model file from keras training.
2. Install [frugally-deep](https://github.com/Dobiasd/frugally-deep).
3. `cd ~/frugally-deep`
4. `python3 keras_export/convert_model.py model.h5 model.json` (May need `unset PYTHONPATH` if python2 is the default python)
5. Query the json model with frugally-deep in C++.

# keras + Tensorflow

Tensorflow C++ API is hard to setup, but it provides powerful batch query and GPU acceleration capabilities.

1. Get the *.h5 model file from keras training.
2. Install [bazel](https://docs.bazel.build/versions/master/install-ubuntu.html).
3. Download tensorflow, and checkout to the version you like: `git clone https://github.com/tensorflow/tensorflow.git` (tested with bazel version: 0.24.1, tensorflow version: 1.14.0)
4. `cd tensorflow && ./configure`
5. `bazel build --verbose_failures --config=opt (--config=cuda) //tensorflow:libtensorflow_cc.so` (Add the cuda option only when GPU is used. This may take a long time.)
6. Get keras_to_tenworflow: `git clone https://github.com/amir-abdi/keras_to_tensorflow`
7. To convert the keras model to graph used in tensorflow C++ API: `python3 keras_to_tensorflow.py --input_model="model.h5" --output_model="model.pb"`
8. Link your project with tensorflow C++ libraries: Check CMakeLists.txt in this repo for details.
9. If your project uses Eigen, make sure it is compatible with Eigen 3.3.90 used by tensorflow.