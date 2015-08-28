# Constainer

Constainer provides a `constexpr`-capable set of container templates with interfaces identical to STL-containers.

	constexpr auto str = ("Hello"_cstr + ' ' + "co").replace(6, 2, "constexpr!").append(2, '!').substr(0, 16);
	static_assert( str == "Hello constexpr!" );

Current features of this library include

 - [**Array**](https://github.com/Arcoth/Constainer/blob/master/Array.hxx), an `std::array` clone.
 - [**BasicVector**](https://github.com/Arcoth/Constainer/blob/master/Vector.hxx), an `std::vector` clone.
 - [**BasicString**](https://github.com/Arcoth/Constainer/blob/master/String.hxx), an `std::basic_string` clone. 
 - [**StableVector**](https://github.com/Arcoth/Constainer/blob/master/StableVector.hxx), a `boost::container::stable_vector` clone. List-like iterator stability meets random-access.
 - [**FlatSet**, **FlatMultiSet**](https://github.com/Arcoth/Constainer/blob/master/FlatSet.hxx), [**FlatMap**, **FlatMultiMap**](https://github.com/Arcoth/Constainer/blob/master/FlatMap.hxx), which are a mix of `boost::container::flat_*` and the standard associative containers. Also, they have corresponding counterparts `StableFlatSet`, `StableFlatMultiSet`, `StableFlatMap`, `StableFlatMultimap`.
 - [**Algorithms**](https://github.com/Arcoth/Constainer/blob/master/Algorithms.hxx) as known from `<algorithm>` and `<iterator>`, and extensions (e.g. `iota_n`, `find_first_not_of`)
 - [**Sophisticated parsers**](https://github.com/Arcoth/Constainer/blob/master/Parser.hxx) for both floating point and integer types.
 - [ADL-supporting range access](https://github.com/Arcoth/Constainer/blob/master/RangeAccess.hxx) functions, including `begin`/`end` (with `r`- and `c`- versions), `size` and `decayed_begin`/-`end`
 - [**Iterator adaptors**](https://github.com/Arcoth/Constainer/blob/master/Iterator.hxx): Fully implemented `reverse_iterator` and `move_iterator`.
 - A few mathematical functions, including `safeMul` (floating point multiplication avoiding implicit overflows so as to preserve `constexpr`-ness) and `pow(Real, int)`
 - .. and more! Check out the [test file](https://github.com/Arcoth/Constainer/blob/master/Testing.cxx) for  examples.

As there is no (quasi-)dynamic memory allocation possible in constant expressions, all containers hold an underlying buffer that also determines their maximum size. However, the size of this buffer can be specified by a corresponding template parameter.

Excpetion safety is only marginally implemented. The strong guarantee is, in many scenarios, hard to give, as it is entirely impossible to use try-catch blocks in `constexpr` functions. **Avoid the use of any of the entities in this library unless you want `constexpr`-ness**.