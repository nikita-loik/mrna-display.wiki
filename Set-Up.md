# Set-Up

Since, at this stage this is a command-line tool, there are several steps to take before you run it on your computer.

## 1. Clone The Tool Repository
If you are not familiar with GitHub, the easiest way for you to get started may be to download the tool repository as a **ZIP** file.

1. 1. go to the [repository homepage](https://github.com/nikita-loik/mrna-display)* 
1. 2. select a big green button `Code`
1. 3. from the drop-down menu select the last option `Download ZIP`

This will save **mrna-display-master.zip** to a default downloads folder on your computer.<br/>
Move it to the **preferred location** on your computer, and unzip it.

## 2. Set Up The Environment

**NB!** set-up procedure was tested **on mac** (will most likely work **on linux** as well).

2. 1. open the terminal<br/>
<t/>**on mac** `⌘ + Space` — `terminal`
2. 2. inside terminal navigate to **mrna-display-master** repository on your computer
```shell
cd DEDICATED_FOLDER_PATH/mrna-display-master
```
2. 3. to check what **shell** you are using run
```shell
echo $SHELL
```
2. 4. to check whether it matches the **shell** in the code run
```shell
head -n1 scripts_shell/get_venv.sh
```
If they don't match, edit the first line of **mrna-display-master/scripts_shell/get_venv.sh**.
2. 5. to set-up virtual environment run
```shell
make venv_get
```
