## Debug symbols location for android studio

Library\\il2cpp\_android\_arm64-v8a\\il2cpp\_cache\\linkresult\_84DC19C374A37C3CE48F82DF78FBE560

C:\\Program Files\\2019.4.30f1\\Editor\\Data\\PlaybackEngines\\AndroidPlayer\\Variations\\il2cpp\\Development\\Libs\\arm64-v8a

## Fix string hash code for core

```c#
private static void UnrandomizeStringHashCode()
    {

        var corelib = AppDomain.CurrentDomain.Load("System.Private.CoreLib");
        try
        {
            var type = corelib.GetType("System.Collections.HashHelpers");
            var hashHelpers = type.GetFields(BindingFlags.Static | BindingFlags.NonPublic | BindingFlags.Public);
            var fi = hashHelpers.First(a => a.Name.Contains("s_UseRandomizedStringHashing"));
            fi.SetValue(null, false);
        }
        catch (Exception e)
        {
            // not a 2.0 core
        }
        try
        {
            var marvin = corelib.GetType("System.Marvin");
            var fieldInfos = marvin.GetFields(BindingFlags.Static | BindingFlags.NonPublic);
            fieldInfos.First(a => a.Name.Contains("DefaultSeed"))
                .SetValue(null, (ulong) 1);
        }
        catch (Exception e)
        {
            // not a 2.1 core 
        }
        Console.WriteLine("string.GetHashCodeCheck " + "HashCode".GetHashCode());
    }
```

## Find offset of field

```c#
     var test = new Test();
        var ptr = *(void**) Unsafe.AsPointer(ref test);
        var ptr2 =  Unsafe.AsPointer(ref test.b);
        int offset = (int) ( (long)ptr2 - (long) ptr);
```

## Importing dll with System.Drawing references

![](https://user-images.githubusercontent.com/16543239/134000203-8e4828c9-5bf3-4473-9040-3f3dc806d13a.png)

![](https://user-images.githubusercontent.com/16543239/134000194-d14a7649-1edf-4e71-8431-a291d3caeb9f.png)

## windows mongo php

you need to download this [https://windows.php.net/downloads/pecl/releases/mongodb/1.10.0/php_mongodb-1.10.0-7.4-nts-vc15-x64.zip](https://windows.php.net/downloads/pecl/releases/mongodb/1.10.0/php_mongodb-1.10.0-7.4-nts-vc15-x64.zip) replace it in D:\\WinNMP\\bin\\PHP\\64bit-php-7.4\\ext then select php version

![](https://media.discordapp.net/attachments/718011926143172648/887567706864369674/unknown.png)

and execute this command in www directory composer require mongodb/mongodb

[https://www.php.net/manual/en/mongodb.tutorial.library.php](https://www.php.net/manual/en/mongodb.tutorial.library.php)

![](https://media.discordapp.net/attachments/718011926143172648/887569089957077002/unknown.png?width=400&height=133)

## build aar

run as administrator

![](https://user-images.githubusercontent.com/16543239/131790578-87a6d65f-5046-490d-8c88-ecb466eb04b6.png)

![](https://user-images.githubusercontent.com/16543239/131790498-0eab1212-e108-4214-ba99-3eab043ed884.png)

build\\outputs\\aar