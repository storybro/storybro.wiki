
TensorFlow Python documentation: https://www.tensorflow.org/api_docs/python

Before jumping into the code in the generator folder there are some key concepts relating to Tensorflow and Machine Learning that you should be aware of:

(off topic)All tensorflow references in code are shorthanded to tf (I would suggest explicitly typing out tensorFlow instead of using this shorthand so no confusion can be made [even if it’s an official shorthand, I find it no excuse in a community project])


**Hyperparameters** (shorthanded to Hparams in generator): “hyperparameter is a parameter whose value is set before the learning process begins. By contrast, the values of other parameters are derived via training.”(Hyperparameters wiki)   Basicly, these are the values that are set before the AI starts running and do not change as the AI learns.  The ones used in Generator are magic number int’s (or floats, never know with python) dealing with batch sizes, thresholds etc. (It would be nice to ask what each one of the n_ variables are in model.py line 8)


**Tensors**: “a tensor is an algebraic object that describes a linear mapping from one set of algebraic objects to another. Objects that tensors may map between include, but are not limited to, vectors and scalars, and, recursively, even other tensors”. (Tensor wiki)
From my understanding this is a general word for all sets that hold numerical values, like vectors, scalars etc.  I found it easy to compare tensors to matrix’s but tensor’s have special rules that force them to conform to specific laws when they are updated, while matrix can simply hold numbers with no specific rules. I found this website helps understand the key differences if you are confused on aspects of tensors (and by extension matrix’s). (https://medium.com/@quantumsteinke/whats-the-difference-between-a-matrix-and-a-tensor-4505fbdc576c)

Tensors used in Tensorflow hold lists of values and depending on their rank decide on whether they are vectors, scalar’s etc (https://www.tensorflow.org/guide/tensor)


**Tensor Shapes** in Tensorflow (**Static Shapes and Dynamic Shapes**): “The shape of a tensor is the number of elements in each dimension. TensorFlow automatically infers shapes during graph construction. These inferred shapes might have known or unknown rank. If the rank is known, the sizes of each dimension might be known or unknown.” (https://www.tensorflow.org/guide/tensor#shape)
I believe this is signifying that a tensor’s shape is defined by how many values are in it’s list, which in turn defines it’s rank (ranks are pretty much it’s length, you can find it by using tf.rank(tensor) I believe

Static shapes do not change at all during runtime while Dynamic shapes can be stretched and pulled around. during a graph construction (what are graph constructions?) they will be automatically be filled in by inference(a good reference: https://blog.metaflow.fr/shapes-and-dynamic-dimensions-in-tensorflow-7b1fe79be363)
