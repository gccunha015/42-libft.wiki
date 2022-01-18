## Description
Allocates space for `number` objects, each with `size` bytes. After allocation, initializes each object to a zero byte.

## Implementation
```c
void	*ft_calloc(size_t number, size_t size)
{
	size_t	total;
	void	*ptr;

	total = number * size;
	ptr = malloc(total);
	if (!ptr)
		return (NULL);
	ft_bzero(ptr, total);
	return (ptr);
}
```

## References
* [calloc and malloc manual page](https://www.freebsd.org/cgi/man.cgi?query=calloc&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)
* [ft_bzero](https://github.com/gccunha015/42-libft/wiki/ft_bzero)