How to step unity and git!


-First you need to install unity, your choice of ide(we might pick one and all use it so we can use the real time collab.

-open your unity, and message koreanpanda345#2878 on discord for access to the unity project you don't have access to it.

-once or if you have permission, open the project.

How to change your default ide for unity!


-We will change your ide if you don't like visual studio.(However i do recommend using visual studio, if you have problems with it, then do this step and message koreanpanda345#2878 that your vs is not working and i will look at it.)

-when unity opens, you will need to go to Edit -> Preferences. A dialog box will open up, go to External Tools, then go to the External Script Editors field and click the dropdown then hit browser and find the ide you want to use in there, and hit ok


What is git and how to use git!

Git is an amazing tool to use, it is used to push your code to github, and pull code. git is a cmdline library, so you will use it in the console, or git bash(git bash is a command prompt version).
go here if you don't have git. -> https://gitforwindows.org/


how do you use git to get the program files for the first time?

-Make a folder in your file explorer, then go into the folder and right click and go to git bash.


-This will open a command prompt, you want to type in there is "git clone https://github.com/koreanpanda345/RelimitStudio.git" then let it download.

-This will let you make the files for you.

What is Pushing And Pulling Code?

The Phrase pushing and pulling code is talking about what your doing to the code. pushing means your "pushing" your changes into github, and pulling means your "pulling" the change code.

To Push code

-the same thing as cloning the file. but you will not type in "git clone", you will type in "git init".
git init will initialize the git folder in the folder your in, if there is no git folder, then it will make one for you.

-then type in "ls" Ls means List in commandline, this will list all the files and folders that are in the folder your in.

-then you will type in "git add <File/Folder name>" (Note: You don't put in the <> this is called a placeholder, it tells you what is need to execute that command.)(if you want to push a folder you will add a / at the end like "git add pandas/".)
and do this for every file/folder you changed.

-Now you have to make a commit.
A commit is like a comment but is explaining what change to the file.

-To do this you will type in 'git commit -m "<What you changed>"' (note that you have to have both beginning and ending quote to do this, if you don't then it will not work.) -m is saying that "" is a message, and is need to commit.

--IF THIS IS YOUR FIRST TIME PUSHING TO THE REPO, THEN DO THIS-> "git remote add origin https://github.com/koreanpanda345/RelimitStudio.git" this will makes a connection between git and your github repo.--

-Now you can type in "git push -u origin RelimitStudio". This will push to github. 

---What you should have a habit of doing is going to the github repo, and check to make sure your changes is pushed, you will know if you don't see your commit in the banner that is blue.---

How to pull code with Git Bash!

--You can only use this when you make your first commit.(Look at how to push code to do this)--

-type in your git bash "git pull origin RelimitStudio"
this will pull code from github and update the files/folders you have.

NOTE: You need to have communication when pushing, make sure no one else is pushing any changes to the same file you did. IF you don't then bad things can happen, so make sure you know what is happening, and communicate that your pushing your changes.


