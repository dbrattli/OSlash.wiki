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

And we can apply it a couple of times:

```python
>>> half = lambda x: x//2
>>> half(half(8))
2
>>> from oslash.util import compose
>>> compose(half, half)(8)
2
```

Everything works as expected. Now you decide that you want to log what happens in this function:

![](http://adit.io/imgs/more_monads/half_with_log.png)

```python
>>> half = lambda x: (x//2, "I just halved %d! % x)
```

Okay, fine. Now what if you want to apply half a couple of times?

![](http://adit.io/imgs/more_monads/half_chain.png)

**Spoilers**: it doesn’t happen automatically. You have to do it yourself:

