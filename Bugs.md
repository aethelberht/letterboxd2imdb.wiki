Bug Report

> # python3 lbd2imdb.py
> 0 films processed.
> Traceback (most recent call last):
>   File "lbd2imdb.py", line 34, in <module>
>     s = r_soup.find("p", "text-link").find('a')['href']
> AttributeError: 'NoneType' object has no attribute 'find'

