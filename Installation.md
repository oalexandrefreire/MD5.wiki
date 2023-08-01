## Package Manager Console (PMC)
You can install a version of the MD5 package using the Package Manager Console (PMC).

```shell
PM> Install-Package MD5 -Version 1.0.0
```
## NuGet Package Manager UI (Visual Studio)
If you are using Visual Studio, you can install the MD5 package via the NuGet Package Manager UI. Follow these steps:

Right-click on your project in the Solution Explorer.
Select "Manage NuGet Packages."
In the "NuGet Package Manager" window, search for "MD5."
Click the "Install" button next to the MD5 package in the search results.
Choose the desired version and click "Install" to add the package to your project.
## Package Reference (via .csproj)
You can also add a reference to the MD5 package directly in your project's .csproj file. Open the .csproj file in a text editor, and add the following <PackageReference> element within the <ItemGroup> element:

```xml
<ItemGroup>
    <PackageReference Include="MD5" Version="2.0.4" />
</ItemGroup>
```
Make sure to adjust the Version attribute to the desired version you want to install.

