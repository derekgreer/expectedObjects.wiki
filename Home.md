# ExpectedObjects
ExpectedObjects is a .Net testing library which implements the [Expected Object pattern](https://lostechies.com/derekgreer/2011/06/24/effective-tests-expected-objects/).  Briefly, the Expected Object pattern is a test pattern which encapsulates test-specific equality for comparing objects within a software system.

# History
The ExpectedObjects library was conceived in early 2011 as a way to facilitate use of the Expected Object pattern without the need to create custom objects for each test scenario.  The library was published under the MIT open source license in June of 2011.

# An Example
The following is an example using the Xunit.net testing library:

```C#
using Xunit;

namespace MyProject.Specs
{
  public class CustomerSpecs
  {        
    [Fact]
    public void ComparingEqualCustomers_ShouldBeEqual()
    {
      // setup 
      var actualCustomer = new Customer
      {
        FirstName = "Silence",
        LastName = "Dogood",
        Address = new Address
        {
          AddressLineOne = "The New-England Courant",
          AddressLineTwo = "3 Queen Street",
          City = "Boston",
          State = "MA",
          PostalCode = "02114"
        }                                            
      };      


      var expectedCustomer = new Customer
      {
        FirstName = "Silence",
        LastName = "Dogood",
        Address = new Address
        {
          AddressLineOne = "The New-England Courant",
          AddressLineTwo = "3 Queen Street",
          City = "Boston",
          State = "MA",
          PostalCode = "02114"
        }                                            
      }.ToExpectedObject();


      // observation
      expectedCustomer.ShouldEqual(actualCustomer);
    }
  }
}
```

# Test Failure Output

When comparing objects which differ in value, ExpectedObjects will throw an exception displaying a list of issues.  

Let's say the above test initialized the actualCustomer variable as follows:

```C#
      var actualCustomer = new Customer
      {
        FirstName = "John",
        LastName = "Doe",
        Address = new Address
        {
          AddressLineOne = "The New-England Courant",
          AddressLineTwo = string.Empty,
          City = "Boston",
          State = string.Empty,
          PostalCode = "02114"
        }
      };
```

In this case, ExpectedObjects will throw an exception containing a description for each of the 4 issues found:

```
Message: The expected object did not match the actual object.

The following issues were found:

1) Customer.FirstName:

  Expected:
    "Silence"
    
  Actual:
    "John"
    


2) Customer.LastName:

  Expected:
    "Dogood"
    
  Actual:
    "Doe"
    


3) Customer.Address.AddressLineTwo:

  Expected:
    "3 Queen Street"
    
  Actual:
    String.Empty
    


4) Customer.Address.State:

  Expected:
    "MA"
    
  Actual:
    String.Empty
```