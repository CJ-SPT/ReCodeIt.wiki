# Manual Re-Mapper

The manual re-mapper can take types in an original assembly, for example `GClass2685` and re-map (re-name) it to a different name, for example `RigClass`. Its able to accomplish this in one of two ways. Using direct renaming where you take a type `GClass2685` and directly assign the name `RigClass` to it. Alternatively and more ideally, you use pattern matching. This allows for version agnostic re-maps. You create a remap based on a specific set of patterns that only that type can match.

For example, take the following classes

```csharp
public class Foo
{
	private string _fooBar = "FooBar";

	public void Bar()
	{
		Console.WriteLine(_fooBar);	
	}
}

public class Bar
{
	private string _bar = "FooBar";
	
	public void Bar()
	{
		Console.WriteLine(_bar);
	}
}
```

If you wanted to re-name the type `Foo` you might think that a direct rename might be the easiest and best approach, and you'd be correct in assuming its the easiest, but not the best.  The best way is to create a pattern that matches the class based on a specific set of circumstances. That way your re-map is version agnostic and will remain the same throughout version changes.

 In this case if you wanted to find `Foo` you could search for the method `Foo.Bar()`, but there's an issue in that. Both `Foo` and `Bar` have a method called `Bar()`.  The next thing we can do is look at the fields of the class, `Foo` has a field named `_fooBar` while `Bar` does not. You can use that to match `Foo`, but not `Bar` using pattern recognition. 