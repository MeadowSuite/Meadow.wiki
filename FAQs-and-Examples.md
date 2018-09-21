### Assert.AreEqual failing when using equal numbers
In certain cases of numeric comparisons, values that are equal but are of different numeric types fail, for example:
```cs
[TestMethod]
public void MyTest()
{
    UInt64 num = 1234;
    Assert.AreEqual(num, 1234);
}
```
Throws exception `Microsoft.VisualStudio.TestTools.UnitTesting.AssertFailedException: 'Assert.AreEqual failed. Expected:<1234 (System.UInt64)>. Actual:<1234 (System.Int32)>. '`

The fix is to specify or cast the types before asserting:
```cs
UInt64 num = 1234;
Assert.AreEqual<UInt64>(num, 1234);
// or..
Assert.AreEqual(num, 1234UL);
// or..
Assert.AreEqual(num, (UInt64)1234);
```