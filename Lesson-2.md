# Render a template

```
python manage.py shell
>>> from django.template import Template, Context
>>> t = Template('My name is {{ name }}.')
>>> c = Context({'name':'Jeremy'})
>>> print(t.render(c))
My name is Jeremy.
>>> c = Context({'name':'Josh'})
>>> print(t.render(c))
My name is Josh.

```

# use a dot
Use a dot to access dictionary keys, attributes, methods, or indices of an object.
## Example 1: Dictionary
```
>>> from django.template import Template, Context
>>> person = {'name':'Jimmy', 'age':'18'}
>>> t = Template('{{ person.name }} is {{person.age}} years old.')
>>> c = Context({'person':person})
>>> t.render(c)
'Jimmy is 18 years old.'
```

## Example 2: Object
```
>>> t = Template('The month is {{date.month}} and the year is {{date.year}}.')
>>> c = Context({'date':d})
>>> t.render(c)
'The month is 10 and the year is 2016.'

## Example 3: Object

```
>>> t = Template('Hello, {{person.first_name}} {{person.last_name}}.')
>>> from django.template import Template, Context
>>> class Person():
...     def __init__(self, first_name, last_name):
...             self.first_name, self.last_name = first_name, last_name
... 
>>> t = Template('Hello, {{person.first_name}} {{person.last_name}}.')
>>> c = Context({'person':Person('Jimmy','Chen')})
>>> t.render(c)
'Hello, Jimmy Chen.'

```

Dot lookups can be summarized like this: when the template system encounters
a dot in a variable name, it tries the following lookups, in this order:
* Dictionary lookup (e.g., foo["bar"])
* Attribute lookup (e.g., foo.bar)
* Method call (e.g., foo.bar())
* List-index lookup (e.g., foo[2])