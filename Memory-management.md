As there is no "dynamic" memory allocation possible in constant expressions, all containers hold an underlying buffer that also determines their maximum size. The size of this buffer can be specified by a corresponding template parameter. The buffer is value-initialized when the container is constructed, which implies value-initialization of all elements.

**All containers require default-constructability of the element type.**

So assuming you're storing class types, there are two options:

 - Your class type is an aggregate. Value-initializing an aggregate either value-initializes every member or initializes it via its _brace-or-equal-initializer_. 

 - Your class is not an aggregate but provides a default constructor. If it isn't user-provided but implicitly-defined, the object is also zero-initialized. If it is trivial, it isn't called. 

([dcl.init]/5, [dcl.init.aggr]/7)

The default constructor has to initialize all elements - explicitly or through _brace-or-equal-initializer_ s. This is required by an important rule in [dcl.constexpr]/(3.4.4):

![screenshot from 2015-08-29 18-21-17](https://cloud.githubusercontent.com/assets/3051413/9563242/d275ec54-4e7d-11e5-97c9-f4143c2f060a.png)

It is presumably optimal wrt to performance if your default constructor has the effect of zero-initializing the object, as the entire buffer can be zero-initialized. As explained above, making sure that your class has a trivial default constructor suffices.

### Vector semantics policy

One of the uglier bits of design: CopyTraits. The default ones are defined as

``` c++
static constexpr pointer copy(pointer s1, const_pointer s2, std::size_t n) {
	return Constainer::copy_n(s2, n, s1);
}

/**< This function is called to actually 'move', not copy. */
static constexpr pointer move(pointer s1, const_pointer s2, std::size_t n) {
	return Constainer::move_n(s2, n, s1);
}

static constexpr pointer assign(pointer s, std::size_t n, const_reference a) {
	return Constainer::fill_n(s, n, a);
}

/**< Called after erase has performed on elements in the container */
static constexpr void destroy(pointer, std::size_t) {}

template <typename U>
static constexpr void assign( reference r, U&& a ) {
	r = std::forward<U>(a);
}
```

`destroy` is used within `BasicString` to append the null-terminator to destroyed sequences, such that the string is null-terminated appropriately at all times, even after erasing. This trait policy was originally planned to solely exist for `BasicString` (so that one does not have to copy the implementation of `BasicVector` and rewrite it for use with char traits). However, there is no reason to needlessly restrict the users flexibility, so she can supply an own copy trait mechanism.

### Memory allocation for non-contiguous containers

`StableVector` and flat associative containers employ [**`ChunkPool`**](https://github.com/Arcoth/Constainer/blob/master/ChunkPool.hxx). Again, an underlying buffer with the aforementioned limitations exists. The interface consists of a few simple functions, most notably `grab` and `free`. The pool uses `Bitset` to manage used chunks.