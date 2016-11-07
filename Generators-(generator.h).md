Generators are declared in `namespace pipe::generator` in the `pipe/generator.h` header. 

The available generators are:

* [[count]] yielding a monotonous infinite counter
* [[repeat]] yielding a repeating function call
* [[to_generator]] providing convertors from iterator pairs and ranges to generators