Header `pipe/functional.h`, in `namespace pipe::functional`.

```c++
struct identity;
```

Represents a functor which accepts one argument and returns it.

**Example:**

```c++
identity id { };
int out = id(42);
// out is 42
```