**What is the goal of the Boards gem?**

The goal of the boards gem is to develop a toolkit that allows ruby programmers, working on their own development machines, to remotely: setup scripts, update scripts and delete scripts running on Raspbery Pi boards, who themselves are connected to a network that accessible to programmatically to developers over the web.

**How would it work?**

Let's assume:
* A programmer has installed the boards gem on their development machine.
* Their development machine has internet connectivity.

Creating a new project:

On the command line they issue the following command.

```bash
boards new <project_name>
```
This creates a directory named <project_name> with the following stub files.

```bash
Gemfile
setup.rb
```




