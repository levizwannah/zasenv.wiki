# Creating your first backend project using ZAS.
To create a php zas project, you should ensure that you have [Composer](https://getcomposer.org/download/) installed on your computer.  

## create project
- Open the directory in which you want to create your project (or `cd` into that directory).
- In that directory, open terminal or command prompt. (or probably you are already in terminal or command prompt)
- run the command `composer create-project levizwannah/zasenv [project directory name]`. replace `[project directory name]` with your project's directory name.  
Example:   
![image](https://user-images.githubusercontent.com/56189552/161596272-0319fb92-b7f7-4594-a1c6-b379a9798c95.png)


**Notice that we used `zasproject` instead of `zas-project` as the [project directory name]**. That's because we are following the ZAS naming convention.

- You will see that your project will be created and when you look in to the project's folder, all the files in zasenv following the ZAS specification will be there.  

![image](https://user-images.githubusercontent.com/56189552/161596549-9b159d81-ecfd-4e18-b711-4ea59b32c859.png)

- After that, you need to update the root directory of the `zas-config.json`. To do so, open your project root folder in the terminal or command line and run `php zas update-root-path`.  

![image](https://user-images.githubusercontent.com/56189552/161596708-f8349e43-d715-448a-b956-370a69bd19ea.png)  
Before updating the root path.

![image](https://user-images.githubusercontent.com/56189552/161596898-f204e1c8-a221-4edc-b146-d395ee169d6f.png)  
command to update the path

![image](https://user-images.githubusercontent.com/56189552/161596990-fc5aa869-2c4c-4fef-844c-1239592d022c.png)  
After updating the root path.

*Incase you are wondering what the root path is, it is the directory at the top of the hierarchy in the ZAS specification (the api directory). In your project, it is the name of your project folder.*

- And that is it, you have created your first zas project.
- Next we will look at the zas-config.json file (the backbone of the zas tool).
