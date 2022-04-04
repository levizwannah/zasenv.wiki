# zas-config.json (The backbone of the Zas tool)
## Introduction
`zas` cli tool runs on configurations specified in the zas-config.json. Notice that the name of the file doesn't follow the ZAS naming convention. This is mainly because after development, all of zas cli components must be removed. But let's forget about the naming and focus on the configurations in the `zas-config.json`.

## It's yours
The `zas-config.json` is totally yours to edit. Just remember that `zas` is running on the configurations you specify in that file. To get you started, there are default configurations in the `zas-config.json` that we will walk you through. You can leave them as they are or change them.

## The configuration structure
As the name suggests, the configuration is written in JSON.  
`{  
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
}`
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
The extensions specifies the extensions to be given to files when they are created. For example, when a class file is created, you might want it to have `.class.php`. Also, the autoloader uses these extensions when loading a particular type of file. The `extensions` has an object as its value. One thing to notice is that, the keys in the extensions object are the same for many other objects in the configuration. We will tell you why that is so.