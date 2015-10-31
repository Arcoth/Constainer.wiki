#Constainer

Constainer provides a `constexpr`-capable set of container and algorithm templates with interfaces identical to STL- and Boost-containers. 

	constexpr auto str = ("Hello"_cstr + " co").replace(6, 2, "constexpr!")
                                             .append(2, '!').substr(0, 16);
	static_assert( str == "Hello constexpr!" );

 + [Features](https://github.com/Arcoth/Constainer/wiki#features) and [planned ones](https://github.com/Arcoth/Constainer/wiki#planned-features)
 + [Compiler support](https://github.com/Arcoth/Constainer/wiki#compiler-support)
 + [Disclaimer](https://github.com/Arcoth/Constainer/wiki#disclaimer)

### Features

#### String converters:

 - [**A static printf implementation**](https://github.com/Arcoth/Constainer/blob/master/StaticPrintf.hxx), fully supporting conventional syntax and more!
 - Sophisticated [**parsers**](https://github.com/Arcoth/Constainer/blob/master/Parser.hxx) for both floating point and integer types.

#### Containers:

 - [**Array**](https://github.com/Arcoth/Constainer/blob/master/Array.hxx), an `std::array` clone.
 - [**BasicVector**](https://github.com/Arcoth/Constainer/blob/master/Vector.hxx), an `std::vector` clone.
 - [**BasicString**](https://github.com/Arcoth/Constainer/blob/master/String.hxx), an `std::basic_string` clone. 
 - [**Bitset**](https://github.com/Arcoth/Constainer/blob/master/Bitset.hxx), an efficient bitset with extra functionality
 - [**StableVector**](https://github.com/Arcoth/Constainer/blob/master/StableVector.hxx), a `boost::container::stable_vector` clone. List-like iterator stability meets random-access.
 - [**FlatSet**, **FlatMultiSet**](https://github.com/Arcoth/Constainer/blob/master/FlatSet.hxx), [**FlatMap**, **FlatMultiMap**](https://github.com/Arcoth/Constainer/blob/master/FlatMap.hxx), which are a mix of `boost::container::flat_*` and the standard associative containers. And don't forget the stable counterparts `StableFlatSet`, `StableFlatMultiSet`, `StableFlatMap` and `StableFlatMultimap`.

#### Algorithms, Iterators &  Miscellaneous:

 - [**Algorithms**](https://github.com/Arcoth/Constainer/blob/master/Algorithms.hxx) as known from `<algorithm>` and `<iterator>`, and extensions (e.g. `iota_n`, `find_first_not_of`)
 - [**ADL-supporting range access**](https://github.com/Arcoth/Constainer/blob/master/RangeAccess.hxx) functions, including `begin`/`end` (with `r`- and `c`- versions), `size` and `decayed_begin`/-`end`
 - [Iterator adaptors](https://github.com/Arcoth/Constainer/blob/master/Iterator.hxx): Fully implemented `reverse_iterator`, `move_iterator` and `transform_iterator`.
 - [Iterator concepts](https://github.com/Arcoth/Constainer/blob/master/Operators.hxx) 
 - A few mathematical functions, including `safeMul` (floating point multiplication avoiding implicit overflows so as to preserve `constexpr`-ness), `pow(Real, int)`, `pow10(Real)`, normalization and floating point modulo
 - .. and more! Check out the [test file](https://github.com/Arcoth/Constainer/blob/master/Testing.cxx) for  examples.

### Planned features

As our team consists of one sole person at the moment, there is a considerable limitation in the amount of work that can be put into developing new features. At the moment, these are things that are being worked towards.

 + A circular buffer, `priority_queue` and heap-algorithms, …
 + A Regex to DFA converter. This is a large thing and will probably be happening next year. Planning is underway.

### Compiler support

| Compiler | Support/Version                       | Notes                                                                                                                                                                                       |
|----------|---------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **GCC**      | **No** (but should change fairly soon)   | See issues [#2](https://github.com/Arcoth/Constainer/issues/2) and [#3](https://github.com/Arcoth/Constainer/issues/3). Should probably be ready to work once both bugs are fixed. Static Printf works atm.     |
| **Clang**    | **Yes: trunk 246282** Partially with 3.6. | Works partially with 3.6, has problems with stable containers though. See issue [#1](https://github.com/Arcoth/Constainer/issues/1).           |
| ICC      | No                                    | [ICC doesn't properly support `constexpr` yet](https://software.intel.com/en-us/articles/c14-features-supported-by-intel-c-compiler). It also ICEs on `Constainer/Array.hxx` (with 20150407). |
| VC++     | No                                    | Frankly, a compiler that doesn't support expression SFINAE in 2015 is probably not even worth mentioning.                                                                                                                                                                                          |

**Further notes**: ICC is also incompatible because a (soon to be published) "static" version of printf requires string literal operator templates, which ICC does not support at the moment.  

#### Disclaimer

**Avoid usage of any of the entities in this library unless you want `constexpr`-ness**. This library is in a pre-alpha state. It is currently bugged and incomplete, and only partially supported by latest compilers.