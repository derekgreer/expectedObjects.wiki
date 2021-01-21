ExpectedObjects uniformly uses a series of strategies for performing comparisons on an object graph and gives priority of an object's own definition of equality (i.e. implementations of ```System.IComparaable``` or types overriding ```Object.Equals(object)```) over the use of its value-based equality strategy (i.e. performing discrete comparisons for each member of the expected object).  In some cases, however, you may not want to rely upon the object's definition of equality and would like to force ExpectedObjects to perform value-based equality.  ExpectedObjects provides a couple of configuration extension methods for such cases.

## Ignoring Object Equality
For cases where you would like ExpectedObjects to ignore the object's overridden ```Object.Equals()``` method as part of its comparison strategies for an entire object graph, the library provides the ```IgnoreEqualsOverride()``` method:

```
  var expected = new CustomResponseType { ... }.ToExpectedObject(ctx => ctx.IgnoreEqualsOverride());
```

## Forcing Value-based Equality by Type
For cases where you would like ExpectedObjects to perform value-based equality for a specific type, the library provides the ```CompareByValue<T>()``` method:

```
  var expected = new CustomResponseType { ... }.ToExpectedObject(ctx => ctx.CompareByValue<ComposedType>());
```


## Design Motivation
There are a number of use cases for using the Expected Objects pattern (xUnit Test Patterns, Meszaros) for which the library seeks to facilitate.  The design decision to prioritize object-defined equality over value-based equality was selected to optimize for what is assumed to be the most common case of performing comparisons for user-defined types which do not provide their own definition of equality. That is to say, the most common scenario is assumed to be comparisons of user-defined types which do not implement ```System.IComparable``` or override ```Object.Equals(object)```.  Many framework-supplied or 3rd-party libraries, however, do express their own definition of equality.  While a composing, user-defined type may not implement ```System.IComparable``` or override ```Equals()```, objects referred to by members within the user-defined object graph may.  Given that what constitutes equality is contextual, the ExpectedObjects library defers to object-defined equality by default.

## Uses Cases
There are two primary use cases for when you might want to configure ExpectedObjects to ignore using the object's definition of equality.  

The first case is to provide precise feedback about differing members.  When ExpectedObjects determines the object being compared does not match what is expected, it throws an exception listing discrete differences.  When strategies respecting the object's definition of equality are used, a full representation of the object is rendered.  For objects with just a few members, this behavior is probably fine, but it can become more difficult to quickly see what members differed for more complex object graphs.

The second case is to decouple use of code represented by the System Under Test (i.e. a returned object being compared) from assertion logic.  In general, it's a best practice for any assertion logic to vary independently from the behavior being tested as you want a regression test suite to fail because the expected behavior changes, not due to changes in how you verify the expected behavior.

## Whither Global Value-based Equality?
With the introduction of ```IgnoreEqualsOverride()``` and ```CompareByValue<T>()```, it may seem that an additional method for globally comparing by value should have been introduced (e.g. ```CompareByValue()```).  The aforementioned methods achieve their targeted behavior by removing and forcing comparison specific strategies provided by the library respectively, whereas a hypothetical method such as ```CompareByValue()``` (irrespective of type) is far more declarative in nature.  While such a method _could_ be created to specifically remove known strategies which perform object-based comparisons, the unbounded nature of such a declaration and the lack of guarantee of such semantics in light of the extensibility of the library makes it less desirable as a library-provided extension method.  Such behavior can be achieved using ExpectedOjects >= 3.4.0 using the following configuration, but caution should be exercised with such an approach given it would not be resilient to the introduction of future object-based comparison strategies (e.g. EquatableComparisonStrategy):

```
    var expected = new CustomResponseType { ... }
        .ToExpectedObject(ctx =>
        {
            ctx.RemoveStrategy<EqualsOverrideComparisonStrategy>();
            ctx.RemoveStrategy<ComparableComparisonStrategy>();
        });
```


