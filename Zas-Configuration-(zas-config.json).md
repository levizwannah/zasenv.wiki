# zas-config.json (The backbone of the Zas tool)
## Introduction
`zas` cli tool runs on configurations specified in the zas-config.json. Notice that the name of the file doesn't follow the ZAS naming convention. This is mainly because after development, all of zas cli components must be removed. But let's forget about the naming and focus on the configurations in the `zas-config.json`.

## It's yours
The `zas-config.json` is totally yours to edit. Just remember that `zas` is running on the configurations you specify in that file. To get you started, there are default configurations in the `zas-config.json` that we will walk you through. You can leave them as they are or change them.

## The configuration structure
As the name suggests, the configuration is written in JSON.
`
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
`
## zas-config.json documentation
### directories
This key specifies the main directories as shown in the ZAS specification.  

The value of this key, as shown, is an object. The object has three properties:
1. `root` - the name of your project root directory (API in ZAS specification and `zasenv` in zasenv)
2. `supporters` - the name of your supporters directory (supporters in ZAS specification). You can give this any name and ensure that directory with such name exists in your project; in the root foler.
3. `actors` - the name of your actors directory (actors in ZAS specification). You can give this any name and ensure that the directory with such name exists in your project; in the root folder. 

As you can see, these have their default values in the zas-config.json.

#### the *php zas update-root-path* command
Now we can explain why you had to run the php zas update-root-path command after creating your project. When you create a new project from `levizwannah/zasenv`, the `directories.root` value is `zasenv`. This folder is very important because almost every make command requires the root path. Hence, to ensure that everything works smoothly, the root path has to be your project root folder's name. When you run the `php zas update-root-path` command, the `directories.root` is updated to your project's root path.

## actors
The actors folder is a folder to holds 