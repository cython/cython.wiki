## CEP 528: Support for Metadefintions (mpdef), like cdef and cpdef.

## Motivation

Support for generating [OpenCl](http://en.wikipedia.org/wiki/OpenCL) code has previously been suggested [[ CEP 525 - OpenCL Support|enhancements/opencl | CEP 525 - OpenCL Support]]. This Concept would provide this feature, while making it possible to implement other similar such as [CUDA](http://en.wikipedia.org/wiki/CUDA), [OpenACC](http://en.wikipedia.org/wiki/OpenACC), or [OpenHMPP](https://en.wikipedia.org/wiki/OpenHMPP) features in a suitable way.

## Requirements

The Main idea is that these tools involve creating a kernel with is compiled and load on to another device, then data can be copied and a function evaluated on the dataset, these kernel are build from c-style code, and function based. cython could add the new function definition type like the existing cdef and cpdef i.e. mpdef and mdef, for defining metafunctions (see Syntax Examples).

These metafunction will be compile to different languages, in theroy this isn't limited to c-style languages but this would take more work.

These language would be defined by extensions, i.e. pyOpenCl could defined a cython extension implementing OpenCl, while pyCuda a cython extension implementing Cuda. All cython provides is the cython language construct and an interface for defining the code generations, possibly using codepy, for easy of extension creation.

The Extensions would also define a cython import module, defining any special functions required for the language likes OpenCls ```get_global_id()```

The Final Task of the Extensions, would be to create simple python function wrappers

i.e.

````
def create_meta_wrapper(code):
    def wrapper(*args, **kwargs):
        safe_args = parse_args(code, args, kwargs)
        ret = call(code, safeargs)
        return ret
    return wrapper
````

 Of course the construct would be much more complicated then this basic example it would need to:
 * Setup correct function name, and argument information
 * Check for valid arguments
 * Check the kernel is setup, if not setup it up
 * Possibly clone memory and copy on to remote memory
 * Call function on remote device
 * Retrieve and Return Result

### Syntax Options:

Here type is a name identifying, what to use i.e. OpenCL, CUDA, OpenACC or OpenHMPP that I know of, there are likely others as well. In theory this could be a python variable supporting runtime code generation.

The First Form creates a python wrapper function to call it with suitable python value

The Second Form, is an internal only function, could still be called using pyopencl or pycuda in theory, however may be hard to find the functions.

#### Option 1:
````
mpdef(type) function(arglist):

mdef(type) function(arglist):
````

Use mpdef similar to a python function

#### Option 2:
````
mpdef<type> function(arglist):

mdef<type> function(arglist):
````

Use mpdef similar to a C++ template construct, clear then Options 1, but less pythonic, as python dosen't use such syntax.

#### Option 1:
````
@metalanguage(type)
cpdef function(arglist):

@metalanguage(type)
cdef function(arglist):
````

More Pythonic, uses existing constructs, however less obvious that this isn't a standard C-style function and it will be executed in a special manner.