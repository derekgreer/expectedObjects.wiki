The following example demonstrates using ExpectedObjects to perform strongly-typed comparisons:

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