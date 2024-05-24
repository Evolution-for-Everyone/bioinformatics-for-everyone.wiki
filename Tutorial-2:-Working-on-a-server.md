## 1. Server? What is that?

Like many bioinformatics labs, our lab has a cluster server - which is just a collection of computers working together, sitting in a room somewhere (in our case, Joe's office!) and centralizing all the data, information and software for our lab's research projects. 

### 🍄 What's cool about a server?
* it allows you to run a lot of different software outside your own laptop, using the combined power of this collection of computers (even heavy analyses that your laptop might not be able to handle!).
* when you run something on a server (like a code, an analysis or a software) it will keep running even after you shut down your laptop/personal computer!
* you don't have to worry about installing all the software for your research project and keeping them updated - our server administrator will do that for you!

_**That sounds awesome! How do I enter the magic world of the server?**_ <br>
Let's learn more about that in the next section ⬇️

## 2. Accessing a server

Our laptops/computers can connect to a server via internet, and for that we just need to use the `ssh` command on our terminal! <br>
The `ssh` command allows you to log in to any server, as long as you have these 4 information:
* server name
* username
* password
* port

..and using the following command: `ssh -p port_number user_name@server_name` <br>
After you type that command, the prompt will ask you for a password, as we'll see in the example below. <br>

### 🍄 The Awarnach server

The Bielawski Group's server is called Awarnach (there's a cool story behind that name, read more [here](https://awarnach.mathstat.dal.ca/dokuwiki/doku.php?id=awarnach:home))

To log in on our server, we will:
1. Open the terminal
2. Use the `ssh` command replacing the port, user name and server name with the proper information. <br>
- Our server's name is: `awarnach.mathstat.dal.ca`, the port is `22` and each one of us has our own username. <br>
Here's how the full command looks like, after I added my own user name `leticiamagpali` (replace that with yours!):

```
ssh -p 22 leticiamagpali@awarnach.mathstat.dal.ca
```
📍**Note**: Your username and password are set up by the server's administrator (ask your supervisor to arrange that and get the admin's contact for troubleshooting)

**🍄 Let's practice!** <br>
Log in to Awarnach using the `ssh` command, and the username and password that were sent to you. <br>
_When you type in your password, nothing will show on the screen_, so just type the full password one time and hit enter. <br> 
After successful log in, your screen should look like this: <br>

![Screenshot 2024-05-23 at 4 58 15 PM](https://github.com/leticiamagpali/vocal-learning-project/assets/71052306/7f9e71e6-3c99-416f-a805-90d0b376de62)

**Ok, now that I'm logged in, what if I want to exit the server?** <br>
That's simple! Just type `exit` on the prompt, and hit enter! <br>
There will be a message to confirm you actually left the server, like this:
```
logout
Connection to awarnach.mathstat.dal.ca closed.
```
**What if I want to change my password?** <br>
You can change your server password at anytime entering the command `passwd` on the terminal prompt. <br>
It will ask you first to type the current password, then the new one. <br>
None of these passwords will show when you type them, so make sure to just type one time and press enter!

## Transferring files from the server to your computer

[work in progress - don't do this part yet]

scp /file/to/send username@remote:/where/to/put


