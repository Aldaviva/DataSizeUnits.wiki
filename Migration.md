Breaking changes across major version upgrades are described here.

# 3 &rarr; 4
## Types
- Enum `Unit` was renamed to `DataSizeUnit` so that it's more clear which library it belongs to when reading code, without having to hover over it to see the namespace.

  <table style="display: table">
  <thead><tr><th>3</th><th>4</th></tr>
  </thead>
  <tbody>
  <tr>
  <td valign="top" width="9999"><pre lang="cs">Unit u = Unit.Megabyte;</pre></td>
  <td valign="top" width="9999"><pre lang="cs">DataSizeUnit u = DataSizeUnit.Megabyte;</pre></td>
  </tr>
  </tbody>
  </table>

- Parsing a `DataSizeUnit` from a string was moved from `DataSize.ParseUnit(string)` to `DataSizeUnit.Parse(string)`.

## Serialization
### JSON and XML

- Serialized format changed from an object containing a quantity and a unit to just a number of bits, in both JSON and XML.
  - The new JSON deserializer is backwards compatible, so it can read the old JSON object format. This does not extend to the JSON serializer, or to the XML serializer or deserializer.

  <table style="display: table">
  <thead><tr><th>3</th><th>4</th></tr></thead>
  <tbody>
  <tr>
  <td valign="top" width="9999"><pre lang="json">{
    "myFileSize": {
      "Quantity": 1024.0,
      "Unit": 1
    }
  }</pre></td>
  <td valign="top" width="9999"><pre lang="json">{
    "myFileSize": 8192
  }</pre></td>
  </tr>
  <tr>
  <td valign="top" width="9999">
  <pre lang="xml">&lt;MyFile&gt;
    &lt;Size&gt;
      &lt;Quantity&gt;1024&lt;/Quantity&gt;
      &lt;Unit&gt;Byte&lt;/Unit&gt;
    &lt;/Size&gt;
  &lt;/MyFile&gt;</pre>
  </td>
  <td valign="top" width="9999"><pre lang="xml">&lt;MyFile&gt;
    &lt;Size bits=&quot;8192&quot;/&gt;
  &lt;/MyFile&gt;</pre></td>
  </tr>
  </tbody>
  </table>

### Strings
- Formatting a `DataSize` to a string using `DataSize.ToString(int, bool, IFormatProvider?)` has a different behavior.
  - The `bool` argument now indicates whether the output should be in a unit of bits, kilobits, megabits, etc. (`true`) or bytes, kilobytes, megabytes, etc. (`false`, default).
  - Previously, it controlled whether the output value should be auto-scaled to the largest unit for which the value would be ≥ 1. Now this overload always auto-scales, which can be disabled by instead calling `ToString(DataSizeUnit, IFormatProvider?)` or `ToString(int, DataSizeUnit, IFormatProvider?)` and explicitly passing the unit you want.

- Formatting a `DataSize` to a string using `ToString(string?, IFormatProvider?)` has a different behavior.
  - The `string?` argument now takes a [standard](https://learn.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-strings) or [custom](https://learn.microsoft.com/en-us/dotnet/standard/base-types/custom-numeric-format-strings) floating-point number format code that would apply to a `double`, such as `N2`.
  - Previously, it took a type-specific format code that conveyed the scaling and precision of the output, such as `A2` for "automatic unit with 2 digits after the decimal point."

- `DataSizeFormatter` has been removed, because one `IFormatProvider` monopolizing a format string is annoying, impractical, and rare. Instead, string formatting is done exclusively with `DataSize.ToString`.

- The JEDEC unit for kilobytes is now printed as the traditional `kB` instead of `KB` by `ToString`. With IEC, it's still printed as `KiB`.

  <table>
  <thead><tr><th>3</th><th>4</th></tr></thead>
  <tbody>
  <tr>
  <td valign="top" width="9999"><pre lang="cs">
  new DataSize(1024).ToString();
  // "1.00 KB"</pre></td>
  <td valign="top" width="9999"><pre lang="cs">
  new DataSize(1024).ToString();
  // "1.00 kB"</pre></td>
  </tr>
  </tbody>
  </table>

# 2 &rarr; 3
## Construction
- `DataSize` instances are now immutable, so if you need a different value, make a different instance instead of modifying the existing one. Instances must be created using the constructor, not a struct initializer.

  <table style="display: table">
  <thead><tr><th>2</th><th>3</th></tr>
  </thead>
  <tbody>
  <tr>
  <td valign="top" width="9999"><pre lang="cs">
  DataSize d = new(1024);
  d.Quantity = 2048;</pre></td>
  <td valign="top" width="9999"><pre lang="cs">
  DataSize d  = new(1024);
  DataSize d2 = new(2048);</pre></td>
  </tr>
  </tbody>
  </table>

- The default unit when constructing a `DataSize` instance without passing any constructor arguments is now bytes instead of bits, to match common usage.

  <table>
  <thead><tr><th>2</th><th>3</th></tr></thead>
  <tbody>
  <tr>
  <td valign="top" width="9999"><pre lang="cs">
  DataSize d = new(1024);
  Debug.Assert(d.Unit, Unit.Bit);</pre></td>
  <td valign="top" width="9999"><pre lang="cs">
  DataSize d = new(1024);
  Debug.Assert(d.Unit, Unit.Byte);</pre></td>
  </tr>
  </tbody>
  </table>
