Header `pipe/generator.h`, in `namespace pipe::generator`.

```c++
template <template <typename, typename> typename Generator = std::experimental::generator, 
          typename Allocator = std::allocator<char>, typename InputIterator>
auto to_generator(InputIterator begin, InputIterator end) -> Generator<typename std::iterator_traits<InputIterator>::value_type, Allocator>;

template <template <typename, typename> typename Generator = std::experimental::generator,
          typename Allocator = std::allocator<char>, typename Range>
auto to_generator(Range& range) -> Generator<typename Range::value_type, Allocator>;

template <template <typename, typename> typename Generator = std::experimental::generator,
          typename Allocator = std::allocator<char>>
auto to_generator();
```

The `to_generator` family of functions create generators from input ranges. 

The first version takes a `begin` and an `end` input iterators and yields each element.
The second version takes a `Range` type on which it expects `begin()` and `end()` methods returning iterators and a declared `Range::value_type`. It iterates over the range and yields each element.
The third version returns an internal type which can be used on the right hand side of `operator|` applied to a range.

**Example:**

```c++
std::vector<int> in { 1, 2, 3 };
auto gen = in | to_generator(); 
// `gen` is a generator over `in` and yields its values
```
