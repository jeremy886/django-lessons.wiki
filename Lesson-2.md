

```
>>> from django import template
>>> t = template.Template('My name is {{ name }}.')
>>> c = template.Context({'name':'Jeremy'})
>>> print(t.render(c))
My name is Jeremy.
>>> c = template.Context({'name':'Josh'})
>>> print(t.render(c))
My name is Josh.
```