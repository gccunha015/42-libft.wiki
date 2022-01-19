## Description
Deletes `lst` and its successive elements by using the function `del` and sets `lst` to a null pointer.

## Implementation
```c
void	ft_lstclear(t_list **lst, void (*del)(void *))
{
	t_list	*next;

	next = *lst;
	while (next)
	{
		next = next->next;
		ft_lstdelone(*lst, del);
		*lst = next;
	}
	lst = NULL;
}
```

## References
* [ft_lstdelone](https://github.com/gccunha015/42-libft/wiki/ft_lstdelone)