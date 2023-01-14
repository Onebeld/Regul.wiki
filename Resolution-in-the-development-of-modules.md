This page provides general rules for module development. These are necessary so that deployment of your modules will be seamless.

### Absolutely:
* Write in the module class the version in this format: **1.0.0.0** (exactly with four digits, no three or two). The reason: the program may not handle versions correctly, I don't know what the reason may be. Example:
```cs
public string Version { get; } = "0.2.0.0";
```
* Your module must be packed in a ZIP archive with Deflate (or Deflate64) compression type. The location of the module must be of this type:

`Author\YourModule\*all files for module*`

This ensures that modules can be safely updated and removed

### Recommended (but not required):
* Specify which languages your module supports and specify your path to the localization files (you need to create a separate folder).
```cs
public Language[] Languages { get; } = new Language[]
{
	new Language("English", "en"),
	new Language("Russian", "ru"),
};

public string PathToLocalization { get; } = "Regul.S3PE/Localization/";
```