## Description
Creates a substring of `s`, starting at index `start` and of maximum length `len`.

## Implementation
```c
char	*ft_substr(char const *s, unsigned int start, size_t len)
{
	size_t	s_len;
	size_t	size;
	char	*sub;

	if (!s)
		return (NULL);
	s_len = ft_strlen(s);
	if (start > s_len)
		return (ft_strdup(""));
	// Checks if its trying to create a substring bigger than `s`
	if (start + len > s_len)
		len = s_len - start;
	size = len + 1;
	sub = (char *) malloc(size * sizeof(char));
	if (!sub)
		return (NULL);
	ft_memcpy(sub, s + start, len);
	sub[len] = '\0';
	return (sub);
}
```

## References
* [jemalloc manual page](https://www.freebsd.org/cgi/man.cgi?query=malloc&apropos=0&sektion=0&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)
* [ft_strlen](https://github.com/gccunha015/42-libft/wiki/ft_strlen)
* [ft_strdup](https://github.com/gccunha015/42-libft/wiki/ft_strdup)
* [ft_memcpy](https://github.com/gccunha015/42-libft/wiki/ft_memcpy)