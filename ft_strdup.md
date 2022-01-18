## Description
Allocates memory for a copy of `str` and copies it.

## Implementation
```c
char	*ft_strdup(const char *str)
{
	return (ft_substr(str, 0, ft_strlen(str)));
}
```

## References
* [strdup manual page](https://www.freebsd.org/cgi/man.cgi?query=strdup&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)
* [ft_strlen](https://github.com/gccunha015/42-libft/wiki/ft_strlen)
* [ft_substr](https://github.com/gccunha015/42-libft/wiki/ft_substr)