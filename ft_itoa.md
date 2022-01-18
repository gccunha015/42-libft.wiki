## Description
Creates a string representing the integer `n`.

## Implementation
```c
char	*ft_itoa(int n)
{
	unsigned int	un;
	size_t			len;
	char			*str;

	len = 0;
	un = n;
	if (n < 0)
	{
		// Transforms the original negative number into its unsigned positive version
		un *= -1;
		len = 1;
	}
	len += determine_len(un);
	str = malloc((len + 1) * sizeof(char));
	if (!str)
		return (NULL);
	if (n < 0)
		str[0] = '-';
	convert(un, str, len - 1);
	str[len] = '\0';
	return (str);
}

static void	convert(unsigned int un, char *str, size_t len)
{
	if (un > 9)
		convert(un / 10, str, len - 1);
	str[len] = (un % 10) + '0';
}

static size_t	determine_len(unsigned int un)
{
	size_t			len;

	len = 1;
	while (un > 9)
	{
		un /= 10;
		len++;
	}
	return (len);
}
```

## References
* [malloc manual page](https://www.freebsd.org/cgi/man.cgi?query=malloc&apropos=0&sektion=0&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)