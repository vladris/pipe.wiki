Functional helpers are declared in `namespace pipe::functional`. The available functors are:

* [[constant]] creates a functor that returns the same value regardless of the arguments it is called with
* [[countdown]] creates a functor that returns `true` `n` times then `false` regardless of the arguments it is called with
* [[counter]] creates a functor that returns an ever-increasing value regardless of the arguments it is called with
* [[identity]] creates a functor that returns the argument it is called with
* [[negate]] creates a functor wrapping a predicate and returns the negation of invoking the wrapped predicate 

