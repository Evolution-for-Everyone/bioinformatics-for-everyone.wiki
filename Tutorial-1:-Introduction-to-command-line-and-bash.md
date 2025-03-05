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

![Screenshot 2024-05-14 at 8 12 07 PM](https://github.com/leticiamagpali/vocal-learning-project/assets/71052306/361ae623-e9ff-46e3-bc01-7bcf6e01f9c7)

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

### 🍄 **Moving to a different directory**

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

🍂 **Now let's go to the directory where we would like to store all of our project's files!** <br> 
* I want to go to my Google Drive directory, which is inside my home directory. <br>
* For that, let's use `cd` followed by the folder name: 
    
```bash
(base) letixa@eugenio ~ % cd Google\ Drive 
(base) letixa@eugenio Google Drive %  
```
    
Note that the `directory_name` on your prompt has now changed from `~` to the name of the directory you moved to (in my case, `Google Drive`)

🍂 **But what if I want to go to a specific folder inside my Google Drive?** <br>
For that, I just need to use `cd` along with the complete path to that folder, like this:

```bash
cd My\ Drive/PhD_Letícia/research_project/chapter2_genes/vocal_learning 
```
> [!NOTE]
> **Remember:** you can check if you are in the right folder by looking at the name on the prompt. <br>
> Mine says ``leticiamagpali@eujenio vocal_learning %``, so I know I'm in the right place!

🍂 **Oh, no! I went too far! How do I go back to the folder right before this one?** <br> 
Just use the option `cd ../` - in this case, `..` literally means "the folder right before this one" <br>
And if you just type `cd` at any time, it will take you back to your home page 😊


### **🍄 Creating and moving directories**

🍂 **Create a sandbox directory**
(a sandbox is a place where we can test everything without compromising our analysis) 

```bash
mkdir sandbox  # use this to create a folder named sandbox
```
Let's go inside our sandbox directory by using `cd sandbox`

But what if I want to create a directory inside a directory? <br>
We can use the `-p` option of `mkdir`, which allows to create a folder with multiple subfolders

```bash
mkdir -p tutorial_1/data/
# this will create a folder named tutorial_1, and a subfolder named data
```

🍂 **Create a file** 

Let's use the command `nano` to create a README.txt file for your sandbox folder

```bash
nano README.txt
```
Write down the content of the file, then use `Ctrl + X` to exit and save the file name

🍂 **Move a file** 

We'll move our `README.txt` file to the `tutorial_1` folder now, using this command:

```bash
mv README.txt tutorial_1
```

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

## **🌺 Creating a folder structure for the next tutorials**
