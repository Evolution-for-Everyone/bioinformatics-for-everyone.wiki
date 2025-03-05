## Learning goals
* [Opening the terminal](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-1:-Introduction-to-command-line-and-bash#1-opening-the-terminal)
* [Using bash in the terminal](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-1:-Introduction-to-command-line-and-bash#2-using-bash-in-the--terminal)
* [Moving to a different directory](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-1:-Introduction-to-command-line-and-bash#-moving-to-a-different-directory) 
* [Creating and moving directories](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-1:-Introduction-to-command-line-and-bash#-creating-and-moving-directories)
* [Pro-tips! Did you know...](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-1:-Introduction-to-command-line-and-bash#pro-tips-did-you-know)
* [Installing software](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-1:-Introduction-to-command-line-and-bash#3-installing-software)

## 🌺 Opening the terminal

🍂 **What is the terminal?**
- The terminal is a text-based interface where you communicate with your computer by typing commands. 
- In the Linux/Unix and MacOS sytems, the terminal uses a programming language called **bash**
- You can use the terminal to do anything you normally do in your computer, like creating and manipulating files and folders, and running programs. 

> **What's so special about the terminal?** <br>
> It allows you to run a lot of programs that don't have a graphic interface! 

Many programs we use for analysis in evolutionary biology don't have a _graphic interface_ - that means they don't have an app, a screen or clickable icons, and we have to interact with them using only programming language.  

🍂 **What does the terminal look like?**

→ **For MacOS/Linux users**
* Locate the **terminal** in the list of apps in your computer and open it! 
* Or use the search option by pressing the F4 key (which should have an eyeglass 🔍 icon) and then typing `terminal` into the search box 
* The terminal icon looks like a black box with a `<` and a `-` <br>
For an example, here's the terminal on my desktop:

![BA9A72A1-630D-42B8-976A-2B3839DDCEFA_1_201_a (6)](https://github.com/user-attachments/assets/d2915b87-28f6-4d86-a832-48a271a52f2a)


→ **For Windows users**
* The Windows native terminal does not work with **bash**, so it's not suitable for our needs. 
* When working with Windows computers, we need to install the Linux system to get access to the terminal. 
* For that, follow [this written tutorial](https://learn.microsoft.com/en-us/windows/wsl/install), or this [video tutorial](https://www.youtube.com/watch?v=sUsTQTJFmjs&ab_channel=ProgrammingKnowledge)


## 🌺 **The structure of the terminal**

- Every time you open your terminal, you will see the following information at the top left corner:

``` bash
    user_name@computer_name directory_name % # if you are using MacOS
    
    user_name@computer_name:directory_path$ # if you are using Linux/Unix
```
> [!IMPORTANT]
> This line is called the **prompt**, and it means the computer is ready to accept a command from you - in other words, it's _prompting_ you.

🦋 **Now let's break down the elements of the prompt:**
* `user_name` and `computer_name` are the names you set up for yourself and your computer <br>
For example, my user name is `letixa` and my computer name is `eujenio`. You can set them to anything you want! 
    
* `directory_name` is the folder you are currently in (*computer people use this fancy name directory, which really just means folder*)
   * some operational systems (OS) will only show the name of the directory, while others will show the whole path to that directory.
   * when you open your terminal, your directory name will show as `~`. This is a path symbol that represents your **HOME directory**

* The `$` or `%` is a prompt symbol, indicating that the terminal is waiting for a command
    
* What about the `(base)` that shows on my screenshot? <br>
This is to indicate which environment you are in - we will see more details about that in the future


## 🌺 Using bash in the  terminal

> [!IMPORTANT]
> ### 🍄 **List of commands**
>
> * `pwd` Print current directory: shows the directory you are in right now
> * `cd` Change directory: moves to a different directory through the path you indicate
> * `ls` List: lists all the contents of a directory (files, subdirectories)
> * `mkdir` Make directory: creates a new directory
> * `mv` Move: move or rename files or directories
> * `nano`: text editor, for creating and editing text files

### 🍄 **Moving between different directories**

🍂 **First, let's find out where we are** (aka our working directory)
* Type `pwd` in your prompt, then hit Enter
* You should see a line of words separated by slashes show up in the next line, similar to the example below:
    
```bash
(base) letixa@eugenio ~ % pwd   
/Users/letixa
```
    
**This line represents the complete pathway to the directory (folder) you are currently in.** <br>
In my case, I am in my home directory, located at `/Users/letixa`. <br>

**🍂 What files inside my home directory? <br>**
   _We can use `ls` to find out! <br>_
* Type `ls` in your prompt, then hit Enter
* The screen will show a bunch of words - these are the names of all folders and files you have inside your home directory. 
    
```bash
(base) letixa@eugenio ~ % ls
Applications            Library                 Public
Desktop                 Mesquite_Support_Files  Zotero
Documents               Movies                  src
Downloads               Music                   zsh-syntax-highlighting
Google Drive            Pictures
```

🍂 **Now let's go to the directory where we will store our tutorial files!** <br> 
* Choose a folder in your home to organize all files for the Bioinformatics for Everyone tutorials. 
* Then, navigate to that folder using `cd` followed by the folder name. <br>
For example, I want to go to my Google Drive directory, which is inside my home directory:
    
```bash
(base) letixa@eugenio ~ % cd Google\ Drive #replace google drive with the name of the folder you chose
(base) letixa@eugenio Google Drive %  
```
    
Note that the `directory_name` on your prompt has now changed from `~` to the name of the directory you moved to (in my case, `Google Drive`).

🍂 **But what if I want to go to a folder that's not where I currently am?** <br>
* For that, you need to use `cd` along with **the complete path to that folder starting from your current location**, like this:

```bash
(base) letixa@eugenio ~ % cd Google\ Drive/My\ Drive/evolution4everyone/bioinformatics-for-everyone
(base) letixa@eugenio bioinformatics-for-everyone % 
```
If I had just used `cd bioinformatics-for-everyone`, it wouldn't work, because there's no such folder in my home directory (where I was). <br>

> [!NOTE]
> **And here we get to an important terminal lesson: <br>**
> A command on the terminal only works if your are running it from the correct location!
> That basically means that:
> * if the file/folder targeted by your command is located where you are, you can just type `[command] [space] [name of file/folder]`
> * **however**, if your target is in a different location, your command needs to inform the path to that file or folder, so you should type `[command] [space] [path to file/folder]`
> We will see many examples of this later!


### **🍄 Creating directories and files**

_Now that you are in the right location to store your tutorials, let's start making some folders to keep things organized!_

🍂 **Create a master directory**
* First, we'll make a master folder to contain everything related to our tutorials.
* For that, let's use the `mkdir` command followed by the name you wish to give your folder, then hit Enter.
For example:
```bash
mkdir tutorials_2025
```
* Now type `ls`, to check if the folder folder was created. You should see it showing up in your screen like this:
```bash
(base) letixa@eugenio bioinformatics-for-everyone % ls
tutorials_2025
```
You may have other folders in there as well - as long as you see the name of the folder you just created, it's all good!

* Let's go inside our `tutorials_2025` directory by using `cd sandbox`
* And let's list what inside of it using `ls` - you should get an empty line, because the folder is empty

```bash
(base) letixa@eugenio tutorials_2025 % ls
(base) letixa@eugenio tutorials_2025 % 
```

🍂 **Create a README file** 

* Let's use the command `nano` to create a README.txt file inside your master folder

```bash
nano README.txt
```
* Type down a title for your README file (for example README - BIOINFORMATICS TUTORIALS 2025) 
* Then use `Ctrl + X`, followed by `Y` and `Enter` to exit and save the file name.
* Now, let's enter `ls` to see what's inside your sandbox folder. You should see a result like this:
```bash
(base) letixa@eugenio tutorials_2025 % ls
README.txt
```

## **🌺 Challenge: Creating a folder structure for the next tutorials**
_Every bioinformatician needs to be organized!_ <br>
On this challenge, we will create folders for each of our tutorials, and some subfolders within them. <br>
In each step, try to type the command by yourself first, then click on the toggle to check. <br>
(Before starting, make sure you are inside the `tutorials_2025` folder)

🍂 Create a directory named `sandbox` <br>
A sandbox is a place where we can test everything without compromising our analysis. It's always good to have one!

<details>

<summary>Click to check command</summary>

```bash
   mkdir sandbox
 ```
</details>

🍂 Create one directory for each of our tutorials you would like to run. <br>
Suggestion of name: `tutorial_1`, `tutorial_2`, etc (always use `_` instead of spaces, because spaces don't go well in the terminal)

<details>

<summary>Click to check command</summary>

You can create all folders at once, like this:
```bash
   mkdir tutorial_1 tutorial_2 tutorial_3 tutorial_4 tutorial_5 tutorial_6
 ```
</details>

* Now when you list the content of your master folder, you should see something like this:
```bash 
(base) letixa@eugenio tutorials_2025 % ls
README.txt tutorial_1 tutorial_3 tutorial_5
sandbox    tutorial_2 tutorial_4 tutorial_6
```

> [!WARNING]
> **Got an error after typing a command?** <br>
> Here's a few things you can check before telling your computer to go to %@#! 
> * Are you in the right folder? 
> * Did you type the right pathways for the input options?
> * Did you spell everything right? No typos?

**Remember**: Computers are really dumb! You have to tell them exactly what you want. <br>
For example, let's say you are running the `mv README.txt tutorial_1` command inside the folder `data`. 
You will get an error like this: 

```bash
mv: rename README.txt to tutorial_1: No such file or directory
```

That is because of two things: 
* the file README.txt is inside the folder `tutorial_1`, not `data`. So the computer tells you: **I can't find your file!**
* in your folder structure, there's no `tutorial_1` folder inside `data` - it's actually the opposite! So the computer tells you: **I can't find your folder!**

Your folder structure is: `sandbox/tutorial_1/data` <br>
> The same way that, if you click through your computer, you will never find a file on a folder it doesn't belong to... <br>
> ...if you tell the computer the wrong path on the command line it will not understand!


## **🌺 Installing software**

→ **Homebrew**: package manager for MacOS
- We'll follow the instructions on the [this page](https://brew.sh/) to install Homebrew
- It will make it easier for us to install all sorts of other software and packages!

→ **Git**: repository manager

**For MacOS:** 

```bash
brew install git 
# This command uses homebrew to install git on your computer
```
**For Linux/Unix:** 
```bash
sudo apt-get install git-all
# Linux has a native function called apt-get install 
# that you can use to get a lot of programs
```

> [!NOTE]
> You can use `git --version` to find out what version of Git you have installed





* But what if I want to create a directory inside a directory? <br>
We can use the `-p` option of `mkdir`, which allows to create a folder with multiple subfolders
Use the command below to create a folder named tutorial_1, and a subfolder named data:

```bash
mkdir -p tutorial_1/data/
```

> [!TIP]
> **How do I go back to the folder right before this one?** <br> 
> * Use the option `cd ../` - in this case, `..` literally means "the folder right before this one" <br>
> * And if you just type `cd` at any time, it will take you back to your home page.

### 🍄 **Pro-tips! Did you know...**

_You can type a command in a folder to be executed somewhere else!_

For that, you just need to specify the complete path to the input files (or at least the partial path, relative to where you are) <br>
Imagine you want to move `README.txt` to `tutorial_1` like before, but you are at your home page in your computer. <br>
No worries! Just give the whole path from the home page, like in the command below:

```bash
mv /Users/leticiamagpali/Desktop/vocal_learning/sandbox/README.txt /Users/leticiamagpali/Desktop/vocal_learning/sandbox/tutorial_1
```

_You can also use `mv` to rename a file!_

Let's say you want to change README.txt to README_tutorial_1.txt <br>
You just have to enter this command:

```bash
mv README.txt README_tutorial_1.txt 
# the first name is the original name of the file, and the second is the new name
```

🍂 **Move a file** 

Now we'll move our `README.txt` file to the `tutorial_1` folder now, using this command:

```bash
mv README.txt tutorial_1
```
