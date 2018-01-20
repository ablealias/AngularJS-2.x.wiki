Install **nodejs** and **npm**(node package manager) latest version. The command `node -v` in command-line shows the installed nodejs version. The command `npm -v` shows the installed version of npm.

Then create a project folder, for example, **HelloWorld**

Now we need to install Angular CLI to setup angularjs project. 

To Install Angular CLI, get into the project folder as like

`D:\User\angular\HelloWorld>npm install -g @angular/cli`

This will install Angular CLI globally. Once finish Angular CLI installation, create a new project by using the command
**`ng`**, for example

`D:\User\angular\HelloWorld>ng new helloworldapp`

it will create all required files and folder structures, after that, it will install all the third-party packages the project will need to function.  

Now, our dev environment is ready for test

To run the application enter the command `ng serve -o` from application folder, for example,
`D:\User\angular\HelloWorld\helloworldapp>ng serve -o`