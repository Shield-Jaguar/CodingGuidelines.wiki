* As a base for all our coding guidelines we use the standards given by the coding language we are using
	* Microsoft .NET guidelines:
		* [Design guidelines](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/)
		* [Naming Guidelines](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-guidelines)
		* Use C# convention for abbrivations
		    * Correct `ApiMatic` wrong: `APIMatic`
		    * Correct `CsConstants` wrong `CSConstants`
	* Each language must follow official guidelines respectively
* The root namespace is `ApiMatic`
    * This can be configured in in .csproj file if the project name is not prefixed with ApiMatic `<RootNamespace>ApiMatic</RootNamespace>`
* Use [EditorConfig](https://docs.microsoft.com/en-us/visualstudio/ide/create-portable-custom-editor-options) to enforce coding styles in Visual Studio
    *  this is alternative to stylecop (an standard .editorconfig file will be checked-in with source code)
* Follow the [SOLID design principles](https://en.wikipedia.org/wiki/SOLID)
* Use an IoC (Inversion of Control) framework to support making loosely coupled and testable code
	* https://docs.microsoft.com/en-us/dotnet/core/extensions/dependency-injection

* Private naming use camel case with underscore prefix. Eg.: `private bool _camelCase;`
* Use Spaces for indentation (not Tabs)
* Do not use `this` keyword to access private and internal members
Eg.:
```
private readonly IFooService _fooService;

public FooController(IFooService fooService)
{
    _fooService = fooService;
}
```
* Create one file per class (nesting of classes is allowed)
* Use [StringInterpolation](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/interpolated) `$""` in place of `String.Format()`
* Single if statements should not be written with braces.
```
if (condition)
	expression;
```
* Use Expression Body for One line Methods/Functions
``` 
internal static string GetControllerNamespaceFromPostfix(string postfix)
     => Humanizer.InflectorExtensions.Pluralize(postfix.ToPascalCase());
```
* Use Smaller classes in more descriptive naming
	* Example: 
		StringUtils Class contains following methods
		* SentenceCase()
		* LowerCase()
		* SplitByWord()
		* UrlEncode()

   Can be divided into smaller utils classes
	* StringCaseUtils
			* SentenceCase 
			* LowerCase
	* StringSplitUtils
			* SplitByWord()
			* SplitByCharacter()
	* StringEncodingUtils
			* UrlEncode()
			* AsciiEncode()



# Best Practices
_Following guidelines are from the author [Zoran Horvat](https://codinghelmet.com/articles) Writer of course [Make your code More Object Oriented](https://app.pluralsight.com/library/courses/c-sharp-code-more-object-oriented/table-of-contents)_
* A class should contain only one public Method. 
* Use defensive coding style
	* if you have object just use it, no need to validate
	* all validations should be checked during construction 


# .NET version

All console Project should use this .NET Core version: 3.1 (LTS release)
    * Future Plans for .Net 5
All libraries should be target .NET Standard 2.0 with C# 8.0
    * Future plans to support Nullable [reference types](https://docs.microsoft.com/en-us/dotnet/csharp/nullable-references)

# Environments

Environment variables are configured through appsettings json files.
	Avoid harding different configuration in code (No code should be commented just to run an particular configuration) 



# Automated Tests
* Unit Tests
	* Create a test project for each project that should be tested. Name it like so: ```{project-name}-unit-tests```
	* Write Unit Tests for business critical code
	* When fixing bugs create unit tests that will catch the case if it were to happen again (in cases where it makes sense)
* Integration tests
	* Limit the use of integration tests to the most important infrastructure scenarios. If a behavior can be tested using either a unit test or an integration test, choose the unit test.
	* Create a test project for each project that should be tested.
	
# Recommended Tools and Libraries
* Use [FluentValidation](https://github.com/JeremySkinner/FluentValidation) for validation
    * Avoid Data Annotations
* If Enums have some logic involved then use classes (Concept form Java Language)
	* Recommend Library [Smart Enum](https://github.com/ardalis/SmartEnum)
* Avoid Loops
	* Converts Loops into LINQ
	* Code that cannot be translated into LINQ should be written in Extension Method
* Collections should always be initialised. 
	* Avoid checking for nulls for collections
	* Use `IEnumerable<T>` or `IReadonlyCollection` avoid using Raw `List<T>`
	* 

# Date and time

Best practices taken from [here](https://stackoverflow.com/a/9489668/989148), [here](https://www.moesif.com/blog/technical/timestamp/manage-datetime-timestamp-timezones-in-api/#) and [here](http://apiux.com/2013/03/20/5-laws-api-dates-and-times/)

Use ISO 8601 for formatting dates. It's humanly readable and contains the timezone when time is included.

Dates with time: `yyyy-MM-dd'T'HH:mm:ssZ`. Use this format when the time part is important.
Dates without time: `yyyy-MM-dd`. Use this format when the time part is not needed.

Validate that dates passed in requests are correctly formatted.

When using dates with time accept any timezone in the requests.

Return dates in UTC.
