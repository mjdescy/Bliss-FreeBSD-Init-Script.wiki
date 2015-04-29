To run Bliss as a [daemon][daemonDef], and ensure that it will start after a reboot, an init script or rc.d script is necessary. Due to the way that Bliss installs, with a read/write cache directory under `/usr/local/bin/bliss` rather than under `/var/cache`, it is much easier to run it as root rather than as a non-privileged user. While this is not acceptable to do so on an Internet-facing, multi-user system, the risks are fairly low within a FreeBSD jail running only Bliss, on a server on a home network not directly accessible from the Internet.

[daemonDef]: https://www.freebsd.org/doc/en/books/handbook/basics-processes.html

[Installing Java][javaInstall] and [running Bliss from the shell][shellRun] at least once are the only prerequisites to this process.

[javaInstall]: ./How-to-install-Java-in-the-jail
[shellRun]: ./How-to-run-Bliss-from-the-shell

**Note:** You will need to edit at least one file to set this up. If you are not comfortable with `vi`, which comes [pre-installed on FreeBSD systems][editors], try `ee`, the [easy editor][ee]. Alternatively, you may install `nano` which is easier to use and has on-screen help at all times.

[editors]: https://www.freebsd.org/doc/en/books/handbook/editors.html
[ee]: https://www.freebsd.org/cgi/man.cgi?query=ee&sektion=1

```sh
$ pkg install nano
```

## Step 5: Configure the Bliss rc.d script

1. Create the [Bliss init script][init] at `/usr/local/etc/rc.d/bliss`.

[init]: https://github.com/mjdescy/Bliss-FreeBSD-Init-Script/blob/master/bliss

	```sh
	$ fetch -o /usr/local/etc/rc.d/bliss https://raw.githubusercontent.com/mjdescy/Bliss-FreeBSD-Init-Script/master/bliss
	```

2. Make the script executable. (This command assumes you are logged in as root and plan to run the service as root.)

	```sh
	$ chmod +x /usr/local/etc/rc.d/bliss
	```

3. Open the `/etc/rc.conf` file for editing. For example:

	```sh
	$ nano /etc/rc.conf
	```

4. Add the following line to `/etc/rc.conf`, save the file, and exit the editor.

	```sh
	bliss_enable="YES"
	```

5. Start the service.

	```sh
	$ service bliss start
	```

6. Stop the service (if/when you want to).

	```sh
	$ service bliss stop
	```

Now you have a Bliss server that will run as a daemon and restart after a reboot.