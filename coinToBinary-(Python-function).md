# The `coinToBinary()` function

This function comes with the [`aleat3.constructor`](http://github.com/diddileija/aleat3/blob/main/aleat3/constructor.py) file, the same than [`Aleatoryous()`](http://github.com/diddileija/aleat3/wiki/aleatoryous-(python-object)). It converts the output from `aleatory.coin` syntaxes, and returns a pseudo binary result (1 or 0). It follows the syntax:

- `"Head"`: return 1.
- `"Tails"`: return 0.

Roughly, it is equivalent to:

```python
def coinToBinary(output):
    if output == "Head":
        return 1
    else:
       return 0
```

Use it when you don't want the string returned by `aleatory.coin`.