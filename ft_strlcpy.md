## Description
Copies up to `dstsize - 1` characters from `src` to `dst` null terminating `dst`.

## Implementation
```c
size_t	ft_strlcpy(char *dst, const char *src, size_t dstsize)
{
	size_t	src_len;

	src_len = ft_strlen(src);
	if (src_len < dstsize)
		// copies 'src' to 'dst' including the null terminating character
		ft_memcpy(dst, src, src_len + 1);
	else if (dstsize)
	{
		// copies 'dstsize - 1' bytes from 'src' to 'dst'
		ft_memcpy(dst, src, dstsize - 1);
		// null terminates 'dst'
		dst[dstsize - 1] = '\0';
	}
	return (ft_strlen(src));
}
```

## References
* [strlcpy manual page](https://www.freebsd.org/cgi/man.cgi?query=strlcpy&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)
* [ft_strlen](https://github.com/gccunha015/42-libft/wiki/ft_strlen)
* [ft_memcpy](https://github.com/gccunha015/42-libft/wiki/ft_memcpy)