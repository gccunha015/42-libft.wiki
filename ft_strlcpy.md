## Description
Copies up to `dstsize - 1` characters from `src` to `dst` null terminating `dst`.

## Implementation
```c
size_t	ft_strlcpy(char *dst, const char *src, size_t dstsize)
{
	// length of 'src'
	size_t	src_len;

	// computes the length of 'src'
	src_len = ft_strlen(src);
	// checks if length of 'src' is smaller than 'dstsize'
	if (src_len < dstsize)
		// copies 'src' to 'dst' including the null terminating character
		ft_memcpy(dst, src, src_len + 1);
	// checks if 'dstsize' is not zero
	else if (dstsize)
	{
		// copies 'dstsize - 1' bytes from 'src' to 'dst'
		ft_memcpy(dst, src, dstsize - 1);
		// null terminates 'dst'
		dst[dstsize - 1] = '\0';
	}
	// returns the length of 'src'
	return (ft_strlen(src));
}
```

## References
* [strlcpy manual page](https://www.freebsd.org/cgi/man.cgi?query=strlcpy&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)
* [ft_memset](https://github.com/gccunha015/42-libft/wiki/ft_memset)