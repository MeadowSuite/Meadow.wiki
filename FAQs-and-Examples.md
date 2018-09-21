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

***

### Performing ECSign, ECRecover, message signing
```cs
// Create a personal message hash the same way as eth_sign (using the "\x19Ethereum Signed Message:\n" prefix).
byte[] messageHash = SolidityUtil.HashPersonalMessage("hello world");

var privateKey = "0x150a5bb56e818a0a59cb327a0d92a799a06c1b850b04d4f355d712ec89a31b75";

// Sign the message and returns the signature object parts (byte[] R, byte[] S, byte V).
var signature = SolidityUtil.ECSign(messageHash, privateKey);

// Recover the public key from the message and signature.
var recoveredPublicKey = SolidityUtil.ECRecover(messageHash, signature);

// Get the account Address of the public key.
var recoveredAddress = SolidityUtil.PublicKeyToAddress(recoveredPublicKey);

// Test that recovered address matches the private key.
Assert.Equal(SolidityUtil.PrivateKeyToAddress(privateKey), recoveredAddress);
```

***

### EC signature format conversions
```cs
byte[] messageHash = SolidityUtil.HashPersonalMessage("hello world");
var privateKey = "0x150a5bb56e818a0a59cb327a0d92a799a06c1b850b04d4f355d712ec89a31b75";
var signature = SolidityUtil.ECSign(messageHash, privateKey);

// Convert signature object into the serialized byte array format:
var signatureSerialized = SolidityUtil.SignatureToRpcFormat(signature);

// Convert the serialized signature back into the signature parts:
var signatureObject = SolidityUtil.SignatureFromRpcFormat(signatureSerialized);
```