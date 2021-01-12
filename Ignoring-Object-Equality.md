ExpectedObjects uniformly uses a series of strategies for performing comparisons on an object graph and gives priority to any object defining its own equality by overriding ```Object.Equals(object)``` over using any value-based equality strategy (i.e. performing discrete comparisons for each member of the expected object).  

There are a number of use cases for using the Expected Objects pattern (xUnit Test Patterns, Meszaros) for which the library seeks to facilitate.  The design decision to prioritize object-defined equality over value-based equality was selected to optimize for what is assumed to be the most common case of performing comparisons for user-defined types which do not provide their own definition of equality. That is to say, the most common scenario is assumed to be comparisons of user-defined types which do not override ```Object.Equals(object)```.  Many framework-supplied or 3rd-party libraries, however, do express their own definition of equality.  While a composing user-defined type may not override ```Equals()```, objects referred to by members within the user-defined object graph may.  Given that what constitutes equality is contextual, the ExpectedObjects library defers to object-defined equality by default.  

In cases where the default behavior of prioritizing object-defined equality isn't desired, ExpectedObjects provides a convenience method for ignoring object-defined equality and rather evaluating equality of each member:

```
  var expected = new CustomResponseType { ... }.ToExpectedObjects(ctx => ctx.IgnoreEqualsOverride());
```

It should be noted that this setting will bypass consideration of any overridden ```Object.Equals(object)``` method for the entire object graph.

