# zas-config.json (The backbone of the Zas tool)
## Introduction
`zas` cli tool runs on configurations specified in the zas-config.json. Notice that the name of the file doesn't follow the ZAS naming convention. This is mainly because after development, all of zas cli components must be removed. But let's forget about the naming and focus on the configurations in the `zas-config.json`.

## It's yours
The `zas-config.json` is totally yours to edit. Just remember that `zas` is running on the configurations you specify in that file. To get you started, there are default configurations in the `zas-config.json` that we will walk you through. You can leave them as they are or change them.

## The configuration structure
As the name suggests, the configuration is written in JSON.  
```
{  
    "directories": {
        "root": "zasenv",
        "supporters": "supporters",
        "actors": "actors"
    },

    "actors": {
        "foreground": "foreground",
        "background": "background"
    },

    "extensions": {
        "class": "class.php",
        "abstractClass": "aclass.php",
        "interface": "ifc.php",
        "trait": "trait.php",
        "constantsClass": "const.php",
        "include": "inc.php",
        "config": "conf"
    },

    "templatePath": {
        "class": "/supporters/templates/class.tpl",
        "abstractClass": "/supporters/templates/aclass.tpl",
        "interface": "/supporters/templates/interface.tpl",
        "trait": "/supporters/templates/trait.tpl",
        "constantsClass": "/supporters/templates/const.tpl"
    },

    "path": {
        "class": "/supporters/classes",
        "abstractClass": "/supporters/abstracts",
        "interface": "/supporters/interfaces",
        "trait": "/supporters/traits",
        "constantsClass": "/supporters/constants",
        "config": "/supporters/configs"
    },

    "nameConventionsRegex": {
        "abstractClass": "^Abstract\\w+$",
        "interface": "^\\w+Interface$",
        "trait": "\\w+Trait$",
        "constantsClass": "\\w+Constants$",
        "class": ".*"
    }  
}
```
## zas-config.json documentation
### directories
This key specifies the main directories as shown in the ZAS specification.  

The value of this key, as shown, is an object. The object has three properties:
1. `root` - the name of your project root directory (API in ZAS specification and `zasenv` in zasenv)
2. `supporters` - the name of your supporters directory (supporters in ZAS specification). You can give this any name and ensure that directory with such name exists in your project; in the root foler.
3. `actors` - the name of your actors directory (actors in ZAS specification). You can give this any name and ensure that the directory with such name exists in your project; in the root folder. 

![image](https://user-images.githubusercontent.com/56189552/161615105-94ac0c60-e0a0-443d-a8df-301e770563b4.png)


As you can see, these have their default values in the zas-config.json.

#### the *php zas update-root-path* command
Now we can explain why you had to run the php zas update-root-path command after creating your project. When you create a new project from `levizwannah/zasenv`, the `directories.root` value is `zasenv`. This folder is very important because almost every make command requires the root path. Hence, to ensure that everything works smoothly, the root path has to be your project root folder's name. When you run the `php zas update-root-path` command, the `directories.root` is updated to your project's root path.

## actors
The actors folder is a folder to holds all the actors: background and foreground. This key also has an object as its value with two keys:
1. `foreground` - the name you want your foreground folder to be (foreground in ZAS).
2. `background` - the name you want your background folder to be (background in ZAS).  
You are at liberty to give these any name just ensure that they are in the actors folder.

![image](https://user-images.githubusercontent.com/56189552/161615349-fe7734d5-f9aa-400c-a9b3-4c1ba809dda8.png)


***Notice that there is no supporters key. This is because the number of subdirectories in the `supporters` directory are not regulated by ZAS specification.***

## extensions
The `extensions` specifies the extensions to be given to files when they are created. For example, when a class file is created, you might want it to have `.class.php`. Also, the autoloader uses these extensions when loading a particular type of file. The `extensions` has an object as its value. One thing to notice is that, the keys in the extensions object are the same for many other objects in the configuration. We will tell you why that is so.  

> **Keys that will remain constant:** below are the keys that will remain constant throughout the configuration
~~~
   class - for class related configurations
   abstractClass - for abstract related configurations
   interface - for interface related configurations
   trait - for trait related configurations
   constantsClass - for constants class related configruation (A constants class is a class that houses constants for another class)
   include - for include files related configurations
   config - for config files related configurations
~~~

In the extensions object, the default extension of a class will be `.class.php` and you can read the rest.  

![image](https://user-images.githubusercontent.com/56189552/161618619-90a55cbf-0e62-4d65-9966-73c081b563e5.png)

## templatePath
When files are created, such as classes, the `zas` populates the created files with a valid php code. The code is taken from templates defined in the templates folder. For example, when a class is created, it will have a code that will be taken from the `class.tpl`. Notice that the full path starting from the name of the supporters is used.   
>**Note:** Do not touch the code in the template files. They have transpilers written for them specifically.  

![image](https://user-images.githubusercontent.com/56189552/161619181-39bd7cc5-8a2a-4a54-8a65-f06f5fb62e7f.png)

## path
The path object specifies the path to the different types of files created. For example, all classes will be created in `supporters/classes` folder. The same is true for the others. One thing we must tell you is that, these folders, if don't exist, will be created by `zas` itself. So you see, your work is truly to configure and let `zas` do the rest.

![image](https://user-images.githubusercontent.com/56189552/161620319-a897cb40-9236-4f04-922e-34ef534fe030.png)

## nameConventionsRegex
This is one of the very important keys in the configuration. It specifies how autoloading will be done and how files will be named. Let's go through every value in this object.
* `abstractClass: ^Abstract\\w+$` - **The regex here indicates that all abstract classes will have their name preceeded by `Abstract`**. This will also be used during autoloading. When the autoloader sees AbstractTest, it will load `test.aclass.php` from the supporters/abstracts folder. 
* `interface: ^\\w+Interface$` - **The regex here indicates that all interfaces created will have *Interface* appended to their names.** During autoloading, when the autoloader sees DatabaseInterface, it will load `database.ifc.php` from the `supporters/interfaces` folder.
* `trait: \\w+Trait$` - **The regex here indicates that all traits created will have *Trait* appended to their names.** During autoloading, when the autoloader sees AssemblerTrait, it will load `assembler.trait.php` from the `supporters/traits`.
* `constantsClass: \\w+Constants$` - **The regex here indicates all constants class created will has *Constants* appended to their names.** At this point, you already know what will happen during autoloading.
* `class: .*` - Class is the odd one here. It has no specific  regex.
> **NOTE**: The regex for class, when tested will match everything. So, always keep it as the last regex. This doesn't mean class should be at the bottom of the list, but the `.*` regex. Whatsoever has it, should be the last element on the list.

![image](https://user-images.githubusercontent.com/56189552/161623176-1ba32533-af62-440c-a3ba-7536f6d1780c.png)


