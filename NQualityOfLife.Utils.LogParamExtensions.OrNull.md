# OrNull

* [Home](.)
#### Related:
* [AsParam](NQualityOfLife.Utils.LogParamExtensions.AsParam)
* [Utils.Common.FormatAsString](NQualityOfLife.Utils.Common.FormatAsString)
* [Utils.Common.IFormatMode](NQualityOfLife.Utils.Common.IFormatMode)
* [Utils.Common.FormatMode](NQualityOfLife.Utils.Common.FormatMode)
* [Utils.Common.DisplayMode](NQualityOfLife.Utils.Common.DisplayMode)
* [Utils.Common.DisplayModeFlags](NQualityOfLife.Utils.Common.DisplayModeFlags)

------------------------------------------------------------------------------------

## C#

```c#

```

------------------------------------------------------------------------------------

## Usage

The `AsParam` methods are most commonly used on error messages to give all the input parameters and their values:
```csharp
public static byte SetOrAdd<K, V>([Mutated] this IDictionary<K, V> dictionary, K key, V value)
{
    string MyParams() => $"({dictionary.AsParam(nameof(dictionary))}, {key.AsParam(nameof(key))}, {value.AsParam(nameof(value))})";
    if (dictionary is null || key is null) { _ = Utils.Log.Error_Null(nameof(dictionary), nameof(key), method: MyParams()); return 0; }
    if (dictionary.ContainsKey(key))
    {
        dictionary[key] = value;
        return 1;
    }
    else
    {
        dictionary.Add(key, value);
        return 2;
    }
}
```

------------------------------------------------------------------------------------

### Errors

------------------------------------------------------------------------------------

### Examples

#### Used In Example:

```c#

```

------------------------------------------------------------------------------------