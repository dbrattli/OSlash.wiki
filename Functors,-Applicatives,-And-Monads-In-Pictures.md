> This is a translation of [Functors, Applicatives, And Monads In Pictures](http://adit.io/posts/2013-04-17-functors,_applicatives,_and_monads_in_pictures.html) from Haskell into Python. Hopefully this should make the article much easier to understand for people who don't know Haskell. All code samples uses the Python [OSlash](https://github.com/dbrattli/OSlash) library (Python 3 only).

How to make the examples work with Python:
```bash
$ pip3 install oslash
python3
>>> from oslash import *
```

Here’s a simple value:

![](http://adit.io/imgs/functors/value.png)

And we know how to apply a function to this value: 

![](http://adit.io/imgs/functors/value_apply.png)

Simple enough. Lets extend this by saying that any value can be in a context. For now you can think of a context as a box that you can put a value in:

![](http://adit.io/imgs/functors/value_and_context.png)

Now when you apply a function to this value, you’ll get different results **depending on the context**. This is the idea that Functors, Applicatives, Monads, Arrows etc are all based on. The Maybe data type defines two related contexts:

![](http://adit.io/imgs/functors/context.png)

```python
class Maybe(Monad, Monoid, Applicative, Functor, metaclass=ABCMeta):
    """The Maybe type encapsulates an optional value. A value of type Maybe a
    either contains a value of (represented as Just a), or it is empty
    (represented as Nothing). Using Maybe is a good way to deal with errors or
    exceptional cases without resorting to drastic measures such as error.
    """
    ...

class Just(Maybe):
    """Represents a value of type Maybe that contains a value (represented as
    Just a).
    """
    ...

class Nothing(Maybe):
    """Represents an empty Maybe that holds nothing (in which case it has the
    value of Nothing).
    """
    ...
```

In a second we’ll see how function application is different when something is a Just a versus a Nothing. First let’s talk about Functors!

# Functors

When a value is wrapped in a context, you can’t apply a normal function to it:

![](http://adit.io/imgs/functors/no_fmap_ouch.png)

This is where `map` comes in (`fmap` in Haskell). `map` is from the street, `map` is hip to contexts. `map` knows how to apply functions to values that are wrapped in a context. For example, suppose you want to apply `(+3)` to `Just 2`. Use `map`:

```python
>>> Just(2).map(lambda x: x+3)
Just 5
```

![](http://adit.io/imgs/functors/fmap_apply.png)

**Bam!** `map` shows us how it’s done! But how does `map` know how to apply the function?

# Just what is a Functor, really?

Functor is an Abstract Base Class (typeclass in Haskell). Here’s the definition:

![](http://adit.io/imgs/functors/functor_def.png)

In Python:
```python
class Functor(metaclass=ABCMeta):
    @abstractmethod
    def map(self, func) -> "Functor":
        return NotImplemented
```

A Functor is any data type that defines how `map` applies to it. Here’s how `map` works:

![](http://adit.io/imgs/functors/fmap_def.png)

So we can do this:

```python
>>> Just(2).map(lambda x: x+3)
Just 5
```

And `map` magically applies this function, because `Maybe` is a `Functor`. It specifies how `fmap` applies to `Just`s and `Nothing`s:

```python
class Just(Maybe):
    def map(self, mapper) -> Maybe:
        result = ...
        return Just(result)
```
```python
class Nothing(Maybe):
    def map(self, _) -> Maybe:
        return Nothing()
```

Here’s what is happening behind the scenes when we write `Just(2).map(lambda x: x+3)`:

![](http://adit.io/imgs/functors/fmap_just.png)

So then you’re like, alright `map`, please apply `lambda x: x+3` to a Nothing?

![](http://adit.io/imgs/functors/fmap_nothing.png)

```python
>>> Nothing().map(lambda x: x+3)
Nothing
```

![](http://adit.io/imgs/functors/bill.png)

_Bill O’Reilly being totally ignorant about the Maybe functor_

Like Morpheus in the Matrix, `map` knows just what to do; you start with `Nothing`, and you end up with `Nothing`! `map` is zen. Now it makes sense why the `Maybe` data type exists. For example, here’s how you work with a database record in a language without `Maybe`:

```python
post = Post.find_by_id(1)
if post
  return post.title
else
  return nil
end
```

But in Python:

```python
find_post(1).map(get_post_title)
```

If `find_post()` returns a post, we will get the title with `get_post_title`. If it returns `Nothing`, we will return `Nothing`! Pretty neat, huh? `%` (`<$>` in Haskell) is the infix version of `map`, so you will often see this instead:

```python
get_post_title % find_post(1)
```

Here’s another example: what happens when you apply a function to a list?

![](http://adit.io/imgs/functors/fmap_list.png)

Lists are functors too! Here’s the definition:

```
class List(Monad, Monoid, Applicative, Functor, list)
```

Okay, okay, one last example: what happens when you apply a function to another function?

```python
map(lambda x: x+2, lambda y: y+3)
```

![](http://adit.io/imgs/functors/function_with_value.png)

Here’s a function applied to another function:

![](http://adit.io/imgs/functors/fmap_function.png)

The result is just another function!

```python
>>> def fmap(f, g):
...   return lambda x: g(f(x))
...
>>> foo = fmap(lambda x: x+3, lambda y: y+2)
>>> foo(10)
15
```

So functions are Functors too!

> It was actually quite easy to define an `fmap` function in Python that made it possible for us to compose functions.

When you use fmap on a function, you’re just doing function composition!

# Applicatives

Applicatives take it to the next level. With an applicative, our values are wrapped in a context, just like Functors:

![](http://adit.io/imgs/functors/value_and_context.png)

But our functions are wrapped in a context too!

![](http://adit.io/imgs/functors/function_and_context.png)

Yeah. Let that sink in. Applicatives don’t kid around. Applicative defines `*` (`<*>` in Haskell), which knows how to apply a function wrapped in a context to a value wrapped in a context:

![](http://adit.io/imgs/functors/applicative_just.png)

i.e:

```python
>>> Just(lambda x: x+3) * Just(2) == Just(5)
True
```

Using `*` can lead to some interesting situations. For example:

```python
>> List([lambda x: x*2, lambda y: y+3]) * List([1, 2, 3])
[2, 4, 6, 4, 5, 6]
```

![](http://adit.io/imgs/functors/applicative_list.png)

Here’s something you can do with Applicatives that you can’t do with Functors. How do you apply a function that takes two arguments to two wrapped values?

```python
>>> (lambda x,y: x+y) % Just(5)
Just functools.partial(<function <lambda> at 0x1003c1bf8>, 5)

>>> Just(lambda x: x+5) % Just(5)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: unsupported operand type(s) for <<: 'Just' and 'Just'
```

Applicatives:

```python
>>> (lambda x,y: x+y) % Just(5)
Just functools.partial(<function <lambda> at 0x1003c1bf8>, 5)

>>> Just(lambda x: x+5) * Just(5)
Just 10
```

`Applicative` pushes `Functor` aside. “Big boys can use functions with any number of arguments,” it says. “Armed with `%` and `*`, I can take any function that expects any number of unwrapped values. Then I pass it all wrapped values, and I get a wrapped value out! AHAHAHAHAH!”

```python
>>> (lambda x,y: x*y) % Just(5) * Just(3)
Just 15
```

And hey! There’s a method called `lift_a2` that does the same thing:

```python
>>> Just(5).lift_a2(lambda x,y: x*y, Just(3))
Just 15
```

# Monads

How to learn about Monads:

1. Get a PhD in computer science.
2. Throw it away because you don’t need it for this section!

Monads add a new twist.

Functors apply a function to a wrapped value:

![](http://adit.io/imgs/functors/fmap.png)

Applicatives apply a wrapped function to a wrapped value:

![](http://adit.io/imgs/functors/applicative.png)

Monads apply a function that returns a wrapped value to a wrapped value. Monads have a function `|` (>>= in Haskell) (pronounced “bind”) to do this.

Let’s see an example. Good ol’ Maybe is a monad:

![](http://adit.io/imgs/functors/context.png)

Just a monad hanging out

Suppose `half` is a function that only works on even numbers:

```python
half = lambda x: Just(x // 2) if (x % 2== 0) else Nothing()
```

![](http://adit.io/imgs/functors/half.png)

What if we feed it a wrapped value?

![](http://adit.io/imgs/functors/half_ouch.png)

We need to use `|` (`>>=` in Haskell) to shove our wrapped value into the function. Here’s a photo of `|`:

![](http://adit.io/imgs/functors/plunger.jpg)

Here’s how it works:

```python
>>> Just(3) | half
Nothing
>>> Just(4) | half
Just 2
>>> Nothing() | half
Nothing
```

What’s happening inside? Monad is another Abstract Base Class (typeclass in Haskell). Here’s a partial definition:

```python
class Monad(metaclass=ABCMeta):
    @abstractmethod
    def bind(self, func) -> "Monad":
        """
        :param Monad[A] self:
        :param Callable[[A], Monad[B]] func:
        :rtype: Monad[B]
        :returns: New Monad wrapping B
        """
```

Where bind (`|` in Python, `>>=` in Haskell) is:

![](http://adit.io/imgs/functors/bind_def.png)

So `Maybe` is a Monad:

```python
class Maybe(Monad, Monoid, Applicative, Functor, metaclass=ABCMeta):
    ...

class Just(Maybe):
    def __init__(self, val):
        self.val = val

    def bind(self, func):
        return Just(func(self.val))

    ...

class Nothing(Maybe):
    def bind(self, func):
        return Nothing()

    ...
```

Here it is in action with a Just 3!

![](http://adit.io/imgs/functors/monad_just.png)

And if you pass in a `Nothing` it’s even simpler:

![](http://adit.io/imgs/functors/monad_nothing.png)

You can also chain these calls:

```python
>>> Just(20) | half | half | half
Nothing
```

![](http://adit.io/imgs/functors/monad_chain.png)

Cool stuff! So now we know that Maybe is a Functor, an Applicative, and a Monad.

## IO Monad

Now let’s mosey on over to another example: the `IO` monad:

![](http://adit.io/imgs/functors/io.png)

Specifically three functions. `get_line` (`getLine` in Haskell) takes no arguments and gets user input:

![](http://adit.io/imgs/functors/getLine.png)

```python
def get_line() -> IO:
    return Get(lambda s: IO(s))
```

`read_file` (`readFile` in Haskell) takes a string (a filename) and returns that file’s contents:

![](http://adit.io/imgs/functors/readFile.png)

```python
def read_file(filename) -> IO:
    return ReadFile(filename, lambda s: IO(s))
```

`put_line` (`putStrLn` in Haskell) takes a string and prints it:

![](http://adit.io/imgs/functors/putStrLn.png)

```python
def put_line(string) -> IO:
    return Put(string, IO(()))
```

All three functions take a regular value (or no value) and return a wrapped value. We can chain all of these using `|`!

![](http://adit.io/imgs/functors/monad_io.png)

```python
get_line() | read_file | put_line
```

Aw yeah! Front row seats to the monad show!

Haskell also provides us with some syntactical sugar for monads, called do notation:

```haskell
foo = do
    filename <- getLine
    contents <- readFile filename
    putStrLn contents
```

> Python does not have a do notation, so we have to write things a bit differently:

```python
foo = get_line() | (lambda filename:
      read_file(filename) | (lambda contents:
      put_line(contents)))
```

# Conclusion

1. A functor is a data type that implements the `Functor` abstract base class.
2. An applicative is a data type that implements the `Applicative` abstract base class.
3. A monad is a data type that implements the `Monad` abstract base class.
4. A `Maybe` implements all three, so it is a functor, an applicative, and a monad.

What is the difference between the three?

![](http://adit.io/imgs/functors/recap.png)

* **functors**: you apply a function to a wrapped value using `map` or `%`
* **applicatives**: you apply a wrapped function to a wrapped value using `*` or `lift`
* **monads**: you apply a function that returns a wrapped value, to a wrapped value using ´|´ or `bind`

So, dear friend (I think we are friends by this point), I think we both agree that monads are easy and a SMART IDEA(tm). Now that you’ve wet your whistle on this guide, why not pull a Mel Gibson and grab the whole bottle. Check out LYAH’s [section on Monads](http://learnyouahaskell.com/a-fistful-of-monads). There’s a lot of things I’ve glossed over because Miran does a great job going in-depth with this stuff.