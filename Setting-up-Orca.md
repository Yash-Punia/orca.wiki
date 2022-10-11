Install the following before setting up on your system - 
- [Git](https://git-scm.com/downloads)
- [npm](https://nodejs.org/en/download/)

### Fork orca 
The main orca repository is maintained by me, so you first need an online (`remote`) copy of the repository on your personal account. This will give you maintainer access to your own remote copy so you can directly upload (`push`) changes to it. Fork the repository by clicking 
![image](https://user-images.githubusercontent.com/21677583/195063112-68a1c5a4-c3aa-4ddf-931e-329f271cb9e4.png) on the top right.

### Clone orca
You got the remote repository, now to download all of the code on your local system. In technical words, `clone` the remote repository. Cloning can be done in many ways. You can directly download the zip file consisting of code, or do it in a fancy way by using git cli (Command Line Interface).

1. Copy the git url of your repository 

![image](https://user-images.githubusercontent.com/21677583/195064142-f5dd70f5-d707-4207-a108-7072a591b135.png)

2. Open up terminal, navigate to your desired project folder, and type in 
```
git clone <git-url>
```
3. Open up your favorite text editor and use that to open up the cloned project folder and there you go! You've successfully cloned the project

### Installing Dependencies
1. Even though you've cloned everything, it is still not ready for testing. Generally projects have a lot of build files and dependencies, which are installed after we do a fresh clone. This is because the dependencies are generally too many, can be of large size, and its just combersome to push so many files knowing they can be generated again by the developer.
2. Let's install the required dependencies and make sure the project is ready for testing. Type in `npm install` in the cloned project directory

`npm` is package manager commonly used for web development. It is used for managing dependencies for our web projects. To put it simply, whatever framework or library we use/work on is installed using `npm`. 

> [Read more about npm](https://docs.npmjs.com/about-npm) before we go further. It is going to be an important tool in the long run.

The project is all set now, let's test it out and understand our codebase