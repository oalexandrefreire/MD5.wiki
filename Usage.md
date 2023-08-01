## Usage

To use the library, you can call the `GetMD5` method on a string, byteArray or stream to get the MD5 hash.
Examples:

```csharp
string hash = "hello world".GetMD5();
```
```csharp
var stream = File.OpenRead("Rondonia.pdf");
string hash = stream.GetMD5();
```
```csharp
byte[] byteArray = Encoding.UTF8.GetBytes("Hello, World!");
string hash = byteArray.GetMD5();
```
To number you can use:
```csharp
string hash = myNumber.ToString().GetMD5():
```
You can also call the Content method on the MD5Hash.Hash class to get the hash from a string, byteArray or Stream

```csharp
string hash = MD5Hash.Hash.Content("hello world");
```