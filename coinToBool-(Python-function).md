# The `coinToBool()` function

It is similar to [`coinToBinary()`](http://github.com/DiddiLeija/aleat3/wiki/coinToBinary-(Python-function)) (it is also defined on [`aleat3.constructor`](http://github.com/diddileija/aleat3/blob/main/aleat3/constructor.py)), but instead of giving back a 1 or a 0, it returns True or False. It follows a similar syntax of [`coinToBinary()`](http://github.com/DiddiLeija/aleat3/wiki/coinToBinary-(Python-function)):

- "Head": Return True.
- "Tails": Return False.

It is equivalent to:

```python
def coinToBool(output):
    if output == "Head":
        return 1
    elif output == "Tails":
       return 0
    else:
        return None
```