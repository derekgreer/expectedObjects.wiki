The following example demonstrates how to ignore comparisons of specific members when using strongly-typed comparisons:

```C#
using ExpectedObjects;
using Xunit;

namespace ExpectedObjectExamples.Specs
{
    public class CustomerSpecs
    {
        [Fact]
        public void ComparingEqualCustomers_ShouldBeEqual()
        {
            // establish context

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
            }.ToExpectedObject(ctx => ctx.Ignore(x => x.Address.AddressLineTwo));

            var actualCustomer = new Customer
            {
                FirstName = "Silence",
                LastName = "Dogood",
                Address = new Address
                {
                    AddressLineOne = "The New-England Courant",
                    AddressLineTwo = "3 King Street",
                    City = "Boston",
                    State = "MA",
                    PostalCode = "02114"
                }
            };


            // observation
            expectedCustomer.ShouldEqual(actualCustomer);
        }
    }
}
```