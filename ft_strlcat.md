## Description
Concatenates `dstsize - strlen(src) - 1` characters from `src` to the end of `dst` null terminating it.

## Implementation
```c
size_t	ft_strlcat(char *dst, const char *src, size_t dstsize)
{
	size_t	dst_len;
	size_t	src_len;

	dst_len = ft_strlen(dst);
	src_len = ft_strlen(src);
	// checks if 'dstsize' and 'dst' are valid
	if (!dstsize || dst_len >= dstsize)
		return (dstsize + src_len);
	// checks if it should copy everything (including the null terminating character) from 'src' to 'dst'
	if (src_len < dstsize - dst_len)
		ft_memcpy(dst + dst_len, src, src_len + 1);
	else
	{
		ft_memcpy(dst + dst_len, src, dstsize - dst_len - 1);
		dst[dstsize - 1] = '\0';
	}
	return (dst_len + src_len);
}
```

## References
* [strlcat manual page](https://www.freebsd.org/cgi/man.cgi?query=strlcat&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)
* [ft_strlen](https://github.com/gccunha015/42-libft/wiki/ft_strlen)
* [ft_memcpy](https://github.com/gccunha015/42-libft/wiki/ft_memcpy)