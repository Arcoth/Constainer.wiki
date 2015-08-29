## Exception safety 

Excpetion safety is only marginally implemented. The strong guarantee is, in many scenarios, tedious to implement, as it is not permitted to use `try`-blocks in `constexpr` functions.<sup>[dcl.constexpr]/(3.4.3)</sup> We can't even use scope guards, as literal types must have trivial destructors.<sup>[basic.types]/(10.5.1)</sup>

**If any special member function of an element type throws an exception, usually no guarantees are given.**

Consider how elements are added in `Vector`:

```c++
template <typename U>
constexpr iterator _insert( const_iterator pos, U&& u ) {
	auto it = _remcv(pos);
	_createInsertionSpace(it, 1);
	traits_type::assign(*it, std::forward<U>(u));
	return it;
}
```
`_createInsertionSpace` shifts elements by using `move_backward` to create some space.
If any of the moves performed throw, this intermediate state of being halfway shifted will persist, making the container entirely unusable. And it's entirely impossible to prevent that from happening. 

**Many of the library functions do throw exceptions** though; This is the preferred way of signalizing an exceptional error. Compilers will show a stack trace if a `throw`-expression is encountered within the invocation of some `constexpr` function in some `constexpr` scenario:

``` c++
constexpr Constainer::FlatSet<int, 1> m{1, 2};
```

Results in

```
…/tmp.cxx:3:39: error: constexpr variable 'm' must be initialized by a constant expression
constexpr Constainer::FlatSet<int, 1> m{1, 2};
                                      ^~~~~~~
…/Constainer/impl/../Assert.hxx:19:3: note: subexpression not valid in a constant expression
                throw Except(std::forward<Args>(args)...);
                ^
…/Constainer/impl/BasicVector.hxx:95:3: note: in call to 'AssertExcept(false, "Invalid attempt to increase container size")'
                AssertExcept<std::length_error>( size() <= MaxN-s, "Invalid attempt to increase container size" );
                ^
…/Constainer/impl/BasicVector.hxx:98:3: note: in call to '&m.FlatTree::_container->_verifySizeInc(1)'
                _verifySizeInc(c); _size += c;
                ^
…/Constainer/impl/BasicVector.hxx:103:3: note: (skipping 9 calls in backtrace; use -fconstexpr-backtrace-limit=0 to see all)
                _verifiedSizeInc(len);
                ^
…/tmp.cxx:3:39: note: in call to 'FlatUniqueTree({&{1, 2}[0], 2})'
constexpr Constainer::FlatSet<int, 1> m{1, 2};
```