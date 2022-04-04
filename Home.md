# What is ZAS?
![ZAS](https://user-images.githubusercontent.com/56189552/161579368-d5278e3d-8736-4c9f-b228-a33860c32a9f.png)

The **Zwannah API Structure (Actors-Supporters Arrangement)** (ZAS or ASA) Specification specifies how files in a standalone Backend (API) (that's based on scripting language) should be arranged to enhance security, maintenance, and tools usage. Tools usage means using tools such as file includers, package managers, and others efficiently. With this structure, it is easy to write and create tools that ensure development meets organizational conventions and standards. For example, a file includer to automatically include classes, interfaces, or traits.

In the ZAS, an API could be any backend that powers some set of frontend. For example, an app that has a mobile, desktop, and web application frontends running on a single backend. The ZAS can work with APIs that use routing to make public their resources. The routing logic should be placed in the `actors/foreground` directory since that's where HTTP requests/responses are allowed.

# What is zasenv?
ZAS Environment (zasenv) is a php work environment based on the ZAS specification. It has a command line interface tool called `zas` that helps you create classes, interfaces, traits, constants class, and abstract classes. The tool helps you follow the convention specified in the `zas-config.json` file with ease. For example, if every class should have extension `.class.php`, each class created using zas will have that extension and placed in its respecitive directory. It is interesting to use `zas`, as you will see later in this wiki. You relax and let `zas` do the heavy lifting.
![zas relax](https://user-images.githubusercontent.com/56189552/161582785-349c22a4-a357-4a10-ad57-cf2794454dea.jpg)


# What is in this wiki?
We extensively document the zas tool in this wiki, giving as many examples as possible. This primarily serves as the documentation of the `zas` php command line interface (CLI) tool.
