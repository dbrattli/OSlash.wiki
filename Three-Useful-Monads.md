> This is a translation of [Three Useful Monads](http://adit.io/posts/2013-06-10-three-useful-monads.html) from Haskell into Python. Hopefully this should make the article much easier to understand for people who don't know Haskell. All code samples uses the Python OSlash library (Python 3 only).

How to make the examples work with Python:
```bash
$ pip3 install oslash
python3
>>> from oslash import *
```

Note: before reading this, you should know what a monad is. Read [this post](https://github.com/dbrattli/OSlash/wiki/Functors,-Applicatives,-And-Monads-In-Pictures) if you don’t!
Here’s a function `half`:

![](http://adit.io/imgs/more_monads/half.png)

In Python:

```python
>>> half = lambda x: x//2
```

And we can apply it a couple of times:

```python
>>> half(half(8))
2
```

Or we can compose the functions together:
```python
>>> from oslash.util import compose
>>> compose(half, half)(8)
2
```

Everything works as expected. Now you decide that you want to log what happens in this function:

![](http://adit.io/imgs/more_monads/half_with_log.png)

```python
>>> half = lambda x: (x//2, "I just halved %d!" % x)
```

Okay, fine. Now what if you want to apply half a couple of times?

![](http://adit.io/imgs/more_monads/half_chain.png)

**Spoilers**: it doesn’t happen automatically. You have to do it yourself:

```python
>>> final_value = (
...    lambda v1, l1: (
...        lambda v2, l2: (v2, l1+l2))(*half(v1))
...    )(*half(8))
```

Yuck! That’s nowhere as nice as:

```python
>>> half(half(8))
```

And what if you have more functions that log things? There’s a pattern here: for each function that returns a log along with a value, we want to combine those logs. This is a side-effect, and monads are great at side effects!

# The Writer monad

![](http://adit.io/imgs/more_monads/writer_monad_on_a_horse.png)
_Writer monad arriving on a horse_

The Writer monad is cool. “Hey dude, I’ll handle the logging,” says Writer. “Go back to your clean code and crank up some Zeppelin!”
Every writer has a log and a return value:

![](http://adit.io/imgs/more_monads/writer_monad.png)

```python
class Writer(Monad, Functor):

    """The writer monad."""
    ...
```

Writer lets us write code like this:

```python
>> half(8) >> half
```

Or you can use the `<=<` function, which does function composition with monads, to get:

which is pretty darn close to `half . half $ 8`. Cool!
You use `tell` to write something to the log. And `return_` puts a value in a Writer. Here’s our new `half` function:

```python
>>> half = lambda x: MonadWriter.tell(
...                      "I just halved %s!" % x
...                  ).bind(
...                      lambda _: Writer.return_(x//2)
...                  )
```