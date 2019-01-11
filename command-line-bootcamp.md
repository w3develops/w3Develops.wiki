Check this out first: https://confluence.atlassian.com/bitbucketserver/basic-git-commands-776639767.html
Homework

-Everyone must read "common questions" on Mozilla Developer Network's "Learn Web Development" guide for homework: 
https://developer.mozilla.org/en-US/docs/Learn/Common_questions#How_the_Web_works              
-Homework review begins at 5:00pm est (ie 1 hour before the daily sessions start) and it is *optional*

*Sidenote*
-What is Shell: https://qr.ae/TUnTEo
-What is Bash: https://qr.ae/TUnTE9              
-What is Git: https://qr.ae/TUnTE9  

-How do I see what commands are avaliable or if when i need help?
1. For bash
A) type: help : To print the total list of bash commands type "help" in your git bash terminal and press enter
B) type: help <command name here> : To print the full description of a command; so you can see what it does and is used for
C) type: <command here> --help : To display a help message, and exit.

2. For Git
A) type: git : to print the total list of git commands type "git" in your git bash terminal and press enter
B) type: git help <git command here> : to open a new page with the full description of the command; so you can see what it does and is used for

*Git/Command line activity start*
BASH commands to control, navigate, and move files and directories (ie folders) on your computer.



THESE ARE COMMAND LINE COMMAND NOT GIT COMMANDS!!!
1. Print your current working directory (tells you what directory (ie folder) you are on): pwd
2. Print what is in the directory your are currently working in: dir
3. Change to your home directory: cd ~
 -Then print your current working directory: pwd
 -Then print what is in the directory you are currently working in: dir
4. Change your current working directory to Desktop: cd Desktop
5. Change your current working directory to its parent directory it: cd ..
6. Change your current working directory to Desktop again: cd Desktop 
 -Then print your current working directory: pwd
 -Then print what is in the directory you are currently working in: dir
7. Make a directory within your desktop directory and name it workspace: mkdir workspace
 -Then print your current working directory: pwd
 -Then print what is in the directory you are currently working in: dir
8. Change directories and make your workspace your current working directory : cd workspace
 -Then print your current working directory: pwd
 -Then print what is in the directory you are currently working in: dir
8. Change directories and make your workspace your current working directory : cd ..
 -Then print your current working directory: pwd
 -Then print what is in the directory you are currently working in: dir
9. Remove the sub directory called workspace from your desktop directory: rmdir workspace
10. Change to your home directory: cd ~
 -Then print your current working directory: pwd
 -Then print what is in the directory you are currently working in: dir
11. Now that you are outside the desktop directory. Create the workspace directory in the desktop directory without changing your current directory: mkdir /c/users/offic/desktop/workspace
12. Change directories into the workspace directory: cd /c/users/offic/desktop/workspace
13. Start a new instance of the windows command interpreter: cmd
14. Print the help information for windows commands: help
14. Quit the windows cmd.exe (windows command interpreter): exit
16. Make a index.html file in your desktop while you are in you are in the workspace directory: echo text example here> /c/users/offic/desktop/index.html
17. Move the index.html that is in your desktop directory to the workspace directory:   mv /c/users/offic/desktop/index.html /c/users/offic/desktop/workspace
18. Make a custom.css file in the workspace directory: $ echo text example here> /c/users/offic/desktop/workspace/custom.css
Rename the custom.css file you just created to index.css: rename
19.  Make a custom.css file in the workspace directory: $ echo text example here> /c/users/offic/desktop/workspace/custom.css
change directories to the workspace directory
Make a index.js file in the workspace directory while workspace is your current working directory
20. 
make a new index.html file and open it with atom: atom index.html
make 5 directories called project 1-5: mkdir project{1..5}
21. Exit the shell: exit

Create a new repository from the command line
echo "# asd" >> README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin https://github.com/JonDevOps/asd.git
git push -u origin master


…or push an existing repository from the command line
git remote add origin https://github.com/JonDevOps/asd.git
git push -u origin master

Git Commands to manage files on servers, collaborate on a project with a team, share code and assets, and avoid editing conflicts


text editor: atom
web browser: firefox developer edition & google chrome
graphics editor: https://www.photopea.com/, gimp, adobe xd(for wireframe mockups), or photoshop($$$)
Version control system: git 
code hosting service: github
htp program: filezilla
automationa system: gulp
