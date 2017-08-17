# Settings

MatCalc (and other tools in the suite) use an XML based settings system to control run time parameters in the program without needing to recompile the MatCalc binary. This mechanism allows the program to save user settings and also for users to adjust settings if they need to.

Within each jar file are settings files with the name *...settings.xml* which can be found in the **res** sub directory.

The settings files are all loaded when the jar is initialized.

## Settings File

A settings file has the following basic template.

```
#!xml

<settings>
  <setting name="name" value="value" />
<settings>
```

Periods or backslashes in the name denote parental relationships in the name so that the setting names can be assembled into a tree structure.

Settings may be nested or use the periods in the name to denote nesting.

```
#!xml

<setting name="x.y.z" value="value" />
```

and

```
#!xml

<setting name="x">
  <setting name="y">
    <setting name="z" value="value" />
  </setting>
</setting>
```

are equivalent.


## Default Settings

The settings within the jar file are designed as the factory default settings prescribed by the module or program developers and should not be altered unless absolutely necessary. Instead, there are two mechanisms for users to alter settings. The first is via default settings. This is designed for creating custom distributions of an application where the settings apply to a small group of users, but it does not require the jar to be recompiled.

1. Create a **res** directory within the application's distribution directory (this will usually exist already)
2. Create a settings file called **default.settings.xml** (this will often already exist too).
3. Create entries for the settings you want to override.
4. When the application starts, the factory settings will be overridden by the those in **default.settings.xml**.

## User Settings

Default settings can be further overridden by user settings by creating a **user.settings.xml** file in the application's main directory. This can be used to store settings specific to a particular user, which differ from the factory or default settings.

Note that MatCalc (and other application's) auto create **user.settings.xml** and update it when users choose preferences in the application so you will find this file is subject to change. If a user's settings become corrupted, you can simply delete **user.settings.xml** or **res/default.settings.xml** and restart the application to return it to its default settings.