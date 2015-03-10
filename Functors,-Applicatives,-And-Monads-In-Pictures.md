> This is a translation of [Functors, Applicatives, And Monads In Pictures](http://adit.io/posts/2013-04-17-functors,_applicatives,_and_monads_in_pictures.html). This time we try and translate it from Haskell to Python.

Here’s a simple value:

![](http://adit.io/imgs/functors/value.png)

And we know how to apply a function to this value: 

![](http://adit.io/imgs/functors/value_apply.png)

Simple enough. Lets extend this by saying that any value can be in a context. For now you can think of a context as a box that you can put a value in:

![](http://adit.io/imgs/functors/value_and_context.png)

Now when you apply a function to this value, you’ll get different results **depending on the context**. This is the idea that Functors, Applicatives, Monads, Arrows etc are all based on. The Maybe data type defines two related contexts:

![](http://adit.io/imgs/functors/context.png)

```
class Maybe(ø.monad.Monad, ø.monoid.Monoid, ø.applicative.Applicative, ø.functor.Functor)
 |  The Maybe type encapsulates an optional value. A value of type Maybe a
 |  either contains a value of (represented as Just a), or it is empty
 |  (represented as Nothing). Using Maybe is a good way to deal with errors or
 |  exceptional cases without resorting to drastic measures such as error.
 |
```

In a second we’ll see how function application is different when something is a Just a versus a Nothing. First let’s talk about Functors!

# Functors

When a value is wrapped in a context, you can’t apply a normal function to it:

![](http://adit.io/imgs/functors/no_fmap_ouch.png)

This is where `fmap` comes in. `fmap` is from the street, `fmap` is hip to contexts. fmap knows how to apply functions to values that are wrapped in a context. For example, suppose you want to apply `(+3)` to `Just 2`. Use `fmap`:

```python
> Just(2).fmap(lambda x: x+3)
Just 5
```

![](http://adit.io/imgs/functors/fmap_apply.png)

**Bam!** `fmap` shows us how it’s done! But how does `fmap` know how to apply the function?

# Just what is a Functor, really?

Functor is a typeclass. Here’s the definition:

![](http://adit.io/imgs/functors/functor_def.png)

A Functor is any data type that defines how `fmap` applies to it. Here’s how `fmap` works:

![](http://adit.io/imgs/functors/fmap_def.png)

So we can do this:

```python
> Just(2).fmap(lambda x: x+3)
Just 5
```

And `fmap` magically applies this function, because `Maybe` is a `Functor`. It specifies how `fmap` applies to `Just`s and `Nothing`s:

```python
class Just(Maybe):
    def fmap(self, mapper) -> Maybe:
        value = self._get_value()
        try:
            result = mapper(value)
        except TypeError:
            result = partial(mapper, value)

        return Just(result)

class Nothing(Maybe):
    def fmap(self, _) -> Maybe:
        return Nothing()
```