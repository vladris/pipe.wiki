Header `pipe/generator.h`, in `namespace pipe::generator`.

```c++
template <typename T = size_t, 
          template <typename, typename> typename Generator = std::experimental::generator, 
          typename Allocator = std::allocator<char>>
auto count(T initial_value = T {}) -> Generator<T, Allocator>;
```

`count` provides an infinite counter over the given type `T` (default is `size_t`) starting from the given initial value (default is `T { }`). Subsequent values are produced by incrementing the counter. 

**Example:**

```c++
std::vector<int> out { }
count<int>(-5) | take_n(5) | collect(std::back_inserter(out)); // out will contain { -5, -4, -3, -2, -1 }
```