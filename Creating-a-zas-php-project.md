# Creating your first backend project using ZAS.
To create a php zas project, you should ensure that you have [Composer](https://getcomposer.org/download/) installed on your computer.  

## create project
- Open the directory in which you want to create your project (or `cd` into that directory).
- In that directory, open terminal or command prompt. (or probably you are already in terminal or command prompt)
- run the command `composer create-project levizwannah/zasenv [project directory name]`. replace `[project directory name]` with your project's directory name.  
Example:   
![image](https://user-images.githubusercontent.com/56189552/161591748-7a8ffd87-168e-40e5-8783-90fa0233e7cc.png)

**Notice that we used `zasproject` instead of `zas-project` as the [project directory name]**. That's because we are following the ZAS naming convention.

- You will see that your project will be created and when you look in to the project's folder, all the files in zasenv following the ZAS specification will be there.  

 ![image](https://user-images.githubusercontent.com/56189552/161592520-e488e88b-68e7-4f7c-8954-932971e48216.png)  

- After that, you need to update the root directory of the `zas-config.json`. To do so, open your project root folder in the terminal or command line and run `php zas update-root-path`.  

 ![image](https://user-images.githubusercontent.com/56189552/161593607-12895d20-7d8b-4090-89cc-191e653c9a69.png)  

*Incase you are wondering what the root path is, it is the directory at the top of the hierarchy in the ZAS specification (the api directory). In your project, it is the name of your project folder.*

- And that is it, you have created your first zas project.
- Next we will look at the zas-config.json file (the backbone of the zas tool).
