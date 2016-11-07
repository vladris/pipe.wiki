Header `pipe/functional.h`, in `namespace pipe::functional`.

```c++
template <typename T>
auto constant(T value);
```

Returns a functor which returns `value` regardless of the arguments it is called with.

**Example:**

```c++
std::vector<int> out { };
repeat(constant(42)) | take_n(5) | collect(std::back_inserter(out)); // out will contain { 42, 42, 42, 42, 42 }
```