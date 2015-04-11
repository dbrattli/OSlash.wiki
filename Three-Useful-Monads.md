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

Or we can compose the functions together to a new function:
```python
>>> from oslash.util import compose
>>> quarter = compose(half, half)
>>> quarter(8)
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
>> half(8) | half
```

Or you can use the Monad `compose` function, which does function composition with monads, to get:

```python
>>> quarter = Monad.compose(half, half)
>>> quarter(8)
2 :: I just halved 8!I just halved 4!
```

which is pretty darn close to `compose(half, half)` that we used before. Cool!
You use `tell` to write something to the log. And `unit` puts a value in a Writer. Here’s our new `half` function:

```python
>>> unit, tell = Writer.unit, MonadWriter.tell
>>>
>>> half = lambda x: tell("I just halved %s!" % x).bind(lambda _: unit(x//2))
```

It returns a `Writer`:

![](http://adit.io/imgs/more_monads/half_writer.png)

And we can use the `run` method to extract the values from the `Writer`:

![](http://adit.io/imgs/more_monads/run_writer.png)

```python
>>> half(8).run()
(4, 'I just halved 8!')
```

But the cool part is, now we can chain calls to half with `|`:

```python
>>> quarter = half(8) | half
>>> quarter.run()
(2, 'I just halved 8!I just halved 4!')
```

Here’s what’s happening:

![](http://adit.io/imgs/more_monads/half_monad_chain.png)

`|`  (>>= in Haskell) magically knows how to combine two writers, so we don’t have to write any of that tedious code ourselves! Here’s the full definition of `|`:

![](http://adit.io/imgs/more_monads/writer_bind_definition.png)

Which is the same boilerplate code we had written before. Except now, `|` takes care of it for us. Cool! We also used `unit` ('return' in Haskell), which takes a value and puts it in a monad:

![](http://adit.io/imgs/more_monads/writer_return_definition.png)

```python
Writer.unit(val) = Writer(val, "")
```

(**Note**: these definitions are _almost_ right. The real `Writer` monad allows us to use any `Monoid` as the log, not just strings. I have simplified it here a bit).
Thanks, Writer monad!

# The Reader Monad

Suppose you want to pass some config around to a lot of functions. Use the `Reader` monad:

![](http://adit.io/imgs/more_monads/reader_monad.png)

The reader monad lets you pass a value to all your functions behind the scenes. For example:

```python
unit = Reader.unit
ask = MonadReader.ask

greeter = ask() | (lambda name: unit("Hello, %s!" % name))
```

`greeter` returns a `Reader` monad:

![](http://adit.io/imgs/more_monads/greeter_reader.png)

Here’s how Reader is defined:

```python
class Reader(Monad, Applicative, Functor):
    ...
```

Reader was always the renegade. The wild card. Reader is different because it’s only field is a function, and this is confusing to look at. But we both understand that you can use `run` (`runReader`in Haskell) to get that function:

![](http://adit.io/imgs/more_monads/run_reader.png)

And then you give this function some state, and it’s used in `greeter`:

![](http://adit.io/imgs/more_monads/run_reader_expanded.png)

```python
>>> greeter.run()("adit")
'Hello, adit!'
```
So when you use `|` (`>>=`in Haskell), you should get a `Reader` back. When you pass in a state to that reader, it should be passed through to every function in that monad.

![](http://adit.io/imgs/more_monads/reader_bind_definition.png)

```python
m | k = Reader(lambda r: (k(m.run(r))).run(r))
```

`Reader` always was a little complex. The complex ones are the best.
`unit`(`return` in Haskell) puts a value in a `Reader`:

![](http://adit.io/imgs/more_monads/reader_return_definition.png)

```python
unit(value) = Reader(lambda _: value)
```

And finally, `ask` gives you back the state that was passed in:

```python
ask() = Reader(lambda x: x)
```

Want to spend some more time with Reader? Turn up the punk rock and [see this longer example](https://gist.github.com/egonSchiele/5752172).

# The State Monad

The State monad is the Reader monad’s more impressionable best friend:

![](http://adit.io/imgs/more_monads/state_monad.png)

She’s exactly like the Reader monad, except you can write as well as read!
Here’s how `State` is defined:

```python
class State(Monad, Functor):
    ...
```

![](http://adit.io/imgs/more_monads/run_state_expanded.png)

You can get the state with `get`, and change it with `put`. Here’s an example:

```python
>>> def greeter():
...     state = get().bind(lambda name:
...                        put("tintin").bind(
...                            lambda _: unit("hello, %s!" % name)))
...     return state
...
>>> greeter().run("adit")
(hello, adit!, "tintin")
```

Nice! Reader was all like “you won’t change me”, but State is committed to this relationship and willing to change.
The definitions for the `State` monad look pretty similar to the definitions for the `Reader` monad:
`unit`:

![](http://adit.io/imgs/more_monads/state_return_definition.png)

```python
    @classmethod
    def unit(cls, value: Any) -> 'State':
        return cls(lambda state: (value, state))
```

`bind` aka `|` (`>>=`in Haskell):

![](http://adit.io/imgs/more_monads/state_bind_definition.png)

```python
   def bind(self, fn: Callable[[Any], 'State']) -> 'State':
        def _(result, state):
            return fn(result).run(state)
        return State(lambda state: _(*self.run(state)))
```

![](http://adit.io/imgs/more_monads/conclusion.png)

Writer. Reader. State. You added three powerful weapons to your Haskell arsenal today. Use them wisely.

# References

* [Why Monads are useful](http://sigfpe.blogspot.com/2006/08/you-could-have-invented-monads-and.html)
* [A good explanation of the Reader monad](http://www.maztravel.com/haskell/readerMonad.html)
