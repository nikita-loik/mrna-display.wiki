It may be that after you test this tool you no longer want it on your computer.

This should help you to remove it, so that it leaves behind not so much as a trace.

**NB!** clean-up procedure was tested **on mac** (will most likely work **on linux** as well).

1. open the terminal<br/>
**on mac** `⌘ + Space` — `terminal`

2. inside terminal navigate to **mrna-display-master** repository on your computer<br/>
`cd DEDICATED_FOLDER_PATH/mrna-display-master`

3. to completely remove the virtual environment run<br/>
`make venv_remove`<br/>

**NB!** this takes only a quick second to run.<br/>

If everything runs successfully the last line should read:<br/>
`===VIRTUAL ENVIRONMENT AND KERNEL REMOVED===`


In the process both previously created directories are removed:
* **mrna-display-master/.venv_mrna_display/** — from the tool's repository
* **~/Library/Jupyter/kernels/mrna_display_py/** — from libraries directory

4. to delete the tool, just remove completely its repository<br/>