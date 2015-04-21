Bliss can be run in the shell under any user account, though that user account must have permissions to execute the script and to write to Bliss's cache directory. Whatever account was used to run the installer is typically the one to use to run the server. Here, we are using the root user.

## Step 4: Run Bliss from the shell

1. Bliss can be run via a Bash shell script that is installed by the installer. Bash is not installed by default in FreeBSD, but can be installed via the command:
	
    ```sh
    pkg install bash
    ```

    Then you can run Bliss via the command:

    ```sh
    $ bash /usr/local/bin/bliss/bin/bliss.sh
    ```

    If you run it this way, it will take over your shell, which is undesirable. Press Control+C to shut it down.

    **Note**: Strictly speaking, installing Bash is not necessary to run Bliss in the shell, and is not necessary at all to run Bliss as a daemon using the init script in this repository. If you choose to skip installing Bash, simply substitute `sh` for `bash` in the commands on this page. There will be a warning message about using the wrong shell, but Bliss will launch.

2. You can also run Bliss in the background (returning access to the shell and allowing you to log off).
	
    ```sh
    	$ nohup bash /usr/local/bin/bliss/bin/bliss.sh &
    ```

    If you do so, you may need to kill the process later on. To do so, there are several options. The most succinct method uses `pkill` to look up Bliss by process name and send it the term signal.

    ```sh
    $ pkill -f bliss
    ```

    You can also look at all the running processes...

    ```sh
    $ ps aux
    ```

    ...and then kill the process ID associated with `openjdk` that appears to be running bliss ("99999" in this example).

    ```sh
    $ kill 99999
    ```

## Next Step

[[How to run Bliss as a FreeBSD daemon]]