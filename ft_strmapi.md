## Description
Creates a new string by applying the function `f` to each character of `s`.

## Implementation
```c
char	*ft_strmapi(char const *s, char (*f)(unsigned int, char))
{
	char			*result;
	unsigned int	idx;

	if (!s)
		return (NULL);
	result = malloc((ft_strlen(s) + 1) * sizeof(char));
	if (!result)
		return (NULL);
	idx = -1;
	while (s[++idx])
		result[idx] = f(idx, s[idx]);
	result[idx] = '\0';
	return (result);
}
```

## References
* [malloc manual page](https://www.freebsd.org/cgi/man.cgi?query=malloc&apropos=0&sektion=0&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)
* [ft_strlen](https://github.com/gccunha015/42-libft/wiki/ft_strlen)