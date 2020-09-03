# Set-Up

Since, at this stage this is a command-line tool, there are several steps to take before you run it on your computer.

## 1. Clone The Tool Repository
If you are not familiar with GitHub, the easiest way for you to get started may be to download the tool repository as a **ZIP** file.

1. go to the [repository homepage](https://github.com/nikita-loik/mrna-display)* 
2. select a big green button `Code`
3. from the drop-down menu select the last option `Download ZIP`

This will save **mrna-display-master.zip** to a default downloads folder on your computer.<br/>
Move it to some preferred location on your computer, and unzip it.

## 2. Set Up The Environment

**NB!** set-up procedure was tested **on mac** (will most likely work **on linux** as well).

1. open the terminal<br/>
**on mac** `⌘ + Space` — `terminal`

2. inside terminal navigate to **mrna-display-master** repository on your computer<br/>
`cd DEDICATED_FOLDER_PATH/mrna-display-master`

3. check whether **shell** you are using matches the **shell** in the code
* to check what **shell** you are using run<br/>
`echo $SHELL`
* to check the **shell** in the code run<br/>
`head -n1 scripts_shell/get_venv.sh`

**IF!** they don't match, edit the first line of **mrna-display-master/scripts_shell/get_venv.sh**.

4. to set-up virtual environment run<br/>
`make venv_get`<br/>

**NB!** this may take a while.<br/>
You will see many lines output in your terminal — hopefully, none of them matter, except the last one.

If everything runs successfully the last line should read<br/>
`===VIRTUAL ENVIRONMENT SET UP===`


In the process two directories are created:
* containing virtual environment — in the tool's repository — **mrna-display-master/.venv_mrna_display/**
* containing ipython kernel — in libraries directory — **~/Library/Jupyter/kernels/mrna_display_py/**