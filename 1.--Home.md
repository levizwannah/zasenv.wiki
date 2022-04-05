# What is ZAS?

The **Zwannah API Structure (Actors-Supporters Arrangement)** (ZAS or ASA) Specification specifies how files in a standalone Backend (API) (that's based on scripting language) should be arranged to enhance security, maintenance, and tools usage. Tools usage means using tools such as file-autoloaders, package managers, and others efficiently. It is easy to write and create tools that ensure development meets organizational conventions and standards with this structure. Read more about Zas here: [ZAS or ASA Specification](https://levizwannah.medium.com/zwannah-api-structure-specification-actors-supporters-arrangement-cd2409e47502)

# What is ZASENV?
ZAS Environment (ZASENV) is a PHP work environment based on the ZAS specification. It has a command-line interface tool called `zas` that helps you create classes, interfaces, traits, constants class, abstract classes, and more. With ease, the tool helps you follow the convention specified in the `zas-config.json` file. For example, if every class should have the extension `.class.php`, each class created using `zas` will have that extension and placed in its respective directory. It is interesting to use `zas`, as you will see later in this wiki. You relax and let `zas` do the heavy lifting.

![zas relax](https://user-images.githubusercontent.com/56189552/161582785-349c22a4-a357-4a10-ad57-cf2794454dea.jpg)


# What is in this wiki?
We extensively document the `zas` tool in this wiki, giving as many examples as possible. This primarily serves as the documentation of the `zas` PHP command-line interface (CLI) tool. 
