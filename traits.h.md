Type traits are declared in `namespace pipe`. Pipe currently implements the following:

* [[is_generator]] trait can be specialized for a given type `T` to provide a member `value` equal to `true` to mark that type as a generator and enable `operator|` composition with algorithms for it