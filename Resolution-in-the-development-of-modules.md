This page provides general rules for module development. These are necessary so that deployment of your modules will be seamless.

### Absolutely:
* Write in the module class the version in this format: **1.0.0.0** (exactly with four digits, no three or two). The reason: the program may not handle versions correctly, I don't know what the reason may be. Example:
```cs
public string Version { get; } = "0.2.0.0";
```
* When you create an archive, never create a folder, and in the folder module, when you open the archive, the user should immediately see the dll-file. Reason: technical features of the Regul module updater (The second example would be correct)

![image](https://user-images.githubusercontent.com/44552715/154985900-04a42af9-1168-48f4-ac4f-6203757766ce.png)
![image](https://user-images.githubusercontent.com/44552715/154986159-ba3ed913-be1e-4ba4-b018-8893a0f15f86.png)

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