ExpectedObjects provides methods for asserting for equality and equivalence.  

The methods ```ShouldEqual()``` and ```ShouldNotEqual()```, as demonstrated in the example for [Strongly-Typed Comparisons](https://github.com/derekgreer/expectedObjects/wiki/Strongly-Typed-Comparisons), are provided for asserting equality between two instances of the same type. 

The methods ```ShouldMatch()``` and ```ShouldNotMatch()```, as demonstrated in [Partial Comparisons](https://github.com/derekgreer/expectedObjects/wiki/Partial-Comparisons), are provided for asserting equivalency between two instances of different types.  While this feature was primarily designed for comparing a returned object to an anonymous expected object, it can also be used to compare different named types with the same structure:

```csharp
using ExpectedObjects;
using Xunit;

namespace MyProject.Specs
{
  public class CustomerSpecs
  {        
    [Fact]
    public void ComparingEqualMessages_ShouldBeEqual()
    {
      // establish context
      var expected = new MessageV1 { OrderNumber = 10 }.ToExpectedObject();
      var actual = new MessageV2 { OrderNumber = 10 };

      // observation
      expected.ShouldMatch(actual);
    }
  }
}
```



