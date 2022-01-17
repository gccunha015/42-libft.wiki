## Definition
```c
int	ft_isalnum(int c)
```

## Parameters
* `c` is the value to be tested

## Description
Checks if the parameter `c` is an ASCII uppercase or lowercase alphabet letter or a decimal digit.

## Return values
If the check is true, returns `1`.  
Otherwise returns `0`.

## My implementation
Checks if `c` is uppercase, lowercase or a decimal digit
```c
int	ft_isalnum(int c)
{
	return (ft_isalpha(c) || ft_isdigit(c));
}
```

## References
* [isalnum manual page](https://www.freebsd.org/cgi/man.cgi?query=isalnum&apropos=0&sektion=0&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)
* [ft_isalpha](https://github.com/gccunha015/42-libft/wiki/ft_isalpha)
* [ft_isdigit](https://github.com/gccunha015/42-libft/wiki/ft_isdigit)