# Only available for Playnite 10 or newer

## PluginConverters

Usage: 
```xaml
<SomeControl SomeProperty={Binding SomeSource, Converter={PluginConverter Plugin=ThemeExtras, Converter=ConverterName}, ConverterParameter=SomeParameter/>
```

### Available ThemeExtras converters

| Converter | Input | Parameter | Output | Description/Example |
| --------- | ----- | --------- | ------ | ------------------- |
| `UrlToAsyncIconConverter` | `string`/`Uri` | - | [`AsyncValue<object>`](https://github.com/felixkmh/PlayniteCommon/blob/ca5b37f0789275740e7eee26e5138619e666ee38/Models/AsyncValue.cs#L11-L55) | Takes the url and turns it into an FavIcon for that url. Either a predefined icon in ThemeExtras or the FavIcon of the domain. [Links Example](https://github.com/felixkmh/DH_Themes/blob/c92e6fe02b0b80765aa91cbc7a36a4d09232101c/source/DH_Dawn/Views/DetailsViewGameOverview.xaml#L1650-L1675) |
| `PowConverter` | Base | Exponent | Base^Exponent | - |
| `MultiplicativeInverseConverter` | Number != 0 | - | 1 / Number | - |
| `MultiplyConverter` | Number | Multiple | Number * Multiple | - |
| `DìvideConverter` | Number | Divisor | Number / Divisor | - |
