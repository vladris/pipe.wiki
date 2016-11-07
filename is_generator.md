Header `pipe/traits.h`, in `namespace pipe`.

```c++
template <typename T>
struct is_generator
{
    static const bool value = false;
};

template <typename T, typename Allocator>
struct is_generator<std::experimental::generator<T, Allocator>>
{
    static const bool value = true;
};
```

`is_generator<std::experimental::generator>::value` is `true`. Clients of this library which wish to use their custom generator types can specialize this type trait to enable `operator|` for a lhs of their type to compose with the Pipe algorithms.

**Example:**

```c++
template <typename T>
struct custom_generator; // custom generator type

template <typename T>
struct pipe::is_generator<custom_gen<T>>
{
    static const bool value = true;
};

// objects of type custom_generator<T> can now act as lhs for Pipe algorithms
```