## Description
Locates the first occurrence of `c` in `s`.

## Implementation
```c
char	*ft_strchr(const char *s, int c)
{
	size_t	s_len;
	size_t	idx;

	s_len = ft_strlen(s);
	idx = -1;
	while (++idx < s_len)
		if (s[idx] == (char) c)
			return ((char *) &s[idx]);
	if (s[idx] == (char) c)
		return ((char *) &s[idx]);
	return (NULL);
}
```

## References
* [strchr manual page](https://www.freebsd.org/cgi/man.cgi?query=strchr&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)
* [ft_strlen](https://github.com/gccunha015/42-libft/wiki/ft_strlen)