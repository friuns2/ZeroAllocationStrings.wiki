## vpn 
host/connect
https://pureinfotech.com/setup-vpn-server-windows-10/

## angular add html pages
1. styles work in \<head\>
2. need remove \<body\> tag
3. relative links must start with /
4. `<app-root style="width: 100%; height: 100%"></app-root>`

## copy files

scp -r root@163.198:/var/www/html/ c:/backup  (use mobaxterm pscp for windows)



## cloud flare ufw
`bash <(curl -sSL https://raw.githubusercontent.com/Paul-Reed/cloudflare-ufw/master/cloudflare-ufw.sh)`

## adb
adb connect 127.0.0.1:5555
adb forward --list


## rdp
http://woshub.com/how-to-allow-multiple-rdp-sessions-in-windows-10/

## Pointers

```c#
object o = 23;
var v = Unsafe.Read<StrongBox<int>>(Unsafe.AsPointer(ref o)); // cast object to StrongBox<int>, Unsafe.Unbox
Debug.Log(v.Value);

int a=0;
int* b = &a;
Debug.Log(new IntPtr(b)); // or (long)b

public static long value=23;
long* ptr = (long*) Unsafe.AsPointer(ref Test4.value);
Debug.Log(*ptr);//23


*(byte *)2866918218400 = 2; //write byte to address 
byte * p = (byte *)2866918218400;  //read byte from address 
Debug.Log(*p);//2
```

```c#
byte[] bytes = new byte[8];
        fixed (void* z = bytes) //same as unsafe.AsPointer but alligned +16
            *(long*) z = 0x01020304;
        foreach (var v in bytes)
            Console.WriteLine(v); //4 3 2 1 0 0 0 0
```

## Hook

[https://github.com/MonoMod/MonoMod.Common/blob/master/RuntimeDetour/Platforms/Native/DetourNativeARMPlatform.cs](https://github.com/MonoMod/MonoMod.Common/blob/master/RuntimeDetour/Platforms/Native/DetourNativeARMPlatform.cs)

[https://github.com/Misaka-Mikoto-Tech/MonoHook/blob/master/Assets/Scripts/UnityHook/MethodHook.cs](https://github.com/Misaka-Mikoto-Tech/MonoHook/blob/master/Assets/Scripts/UnityHook/MethodHook.cs)

[https://github.com/BepInEx/BepInEx/blob/master/BepInEx.IL2CPP/Hook/IL2CPPDetourMethodPatcher.cs](https://github.com/BepInEx/BepInEx/blob/master/BepInEx.IL2CPP/Hook/IL2CPPDetourMethodPatcher.cs)

## Debug symbols location for android studio

https://github.com/bandures/Unity-ProfilingTools/blob/master/Documentation~/com.unity.profilingtools.md

Library\\il2cpp\_android\_arm64-v8a\\il2cpp\_cache\\linkresult\_84DC19C374A37C3CE48F82DF78FBE560

C:\\Program Files\\2019.4.30f1\\Editor\\Data\\PlaybackEngines\\AndroidPlayer\\Variations\\il2cpp\\Development\\Libs\\arm64-v8a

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

## apache unlimited connections + php

https://askubuntu.com/questions/378734/how-to-configure-apache-to-run-php-as-fastcgi-on-ubuntu-12-04-via-terminal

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