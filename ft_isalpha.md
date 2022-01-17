## Definition
```c
int	ft_isalpha(int c)
```

## Parameters
* `c` is the value to be tested

## Description
Checks if the parameter `c` is an ASCII uppercase or lowercase alphabet letter.

## Return values
If the check is true, returns `1`.  
Otherwise returns `0`.

## My implementation
Checks if `c` is uppercase or lowercase
```c
int	ft_isalpha(int c)
{
	return (ft_isupper(c) || ft_islower(c));
}
```

Checks if `c` is uppercase
```c
static int	ft_isupper(int c)
{
	return (c >= 'A' && c <= 'Z');
}
```

Checks if `c` is lowercase
```c
static int	ft_islower(int c)
{
	return (c >= 'a' && c <= 'z');
}
```

## References
* [isalpha manual page](https://www.freebsd.org/cgi/man.cgi?query=isalpha&apropos=0&sektion=0&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)