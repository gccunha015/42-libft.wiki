## Description
Locates the last occurrence of `c` in `s`.

## Implementation
```c
char	*ft_strrchr(const char *s, int c)
{
	size_t	idx;

	idx = ft_strlen(s) + 1;
	while (--idx > 0)
		if (s[idx] == (char) c)
			return ((char *) &s[idx]);
	if (s[idx] == (char) c)
		return ((char *) &s[idx]);
	return (NULL);
}
```

## References
* [strrchr manual page](https://www.freebsd.org/cgi/man.cgi?query=strrchr&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)
* [ft_strlen](https://github.com/gccunha015/42-libft/wiki/ft_strlen)