`tensorflow` for `python 3.7`

```
pip3 install https://storage.googleapis.com/tensorflow/mac/cpu/tensorflow-1.8.0-py3-none-any.whl
```

* replace `async` to `async1`
```
$ edit /usr/local/lib/python3.7/site-packages/tensorflow/python/pywrap_tensorflow_internal.py
```


```
using PyCall
tf = pyimport("tensorflow")
o = tf[:random_normal]((3,3))
@pyimport tensorflow.python.keras.backend as K
sess = K.get_session()
array = sess[:run](o)

Base.getproperty(o::PyObject, name::Symbol) = (:o == name ? getfield : getindex)(o, name)
Base.setproperty!(o::PyObject, name::Symbol, x) = :o == name ? setfield!(o, name, x) : setindex!(o, x, name)

array = sess.run(o)
@info :array array
```


```
@pyimport imp
pyload(name::String, path=pwd()) = imp.load_module(name, imp.find_module(name, [path])...)
pydir(o::PyObject) = PyObject(PyCall.@pycheckn ccall(@pysym(:PyObject_Dir), PyPtr, (PyPtr,), o))

# load c.py
# pyload("c")
```