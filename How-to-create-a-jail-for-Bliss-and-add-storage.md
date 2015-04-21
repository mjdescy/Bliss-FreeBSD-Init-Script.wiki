These instructions apply to FreeNAS, but you can adapt them to work on vanilla FreeBSD. The main difference is in [how to create the jail][1] and add storage.

[1]: https://www.freebsd.org/doc/en/books/handbook/jails-build.html

## Step 1: Create jail and add storage

1. Use the FreeNAS web GUI to create a new jail named `bliss`. (On FreeNAS 9.2, create a "plugin" jail.)

2. SSH into FreeNAS as root, or use the command line in the web GUI.

3. Enter the jail.

    ```sh
    $ jexec bliss tcsh
    ```

4. Use the FreeNAS GUI to mount your music library folder to the directory created in the prior step. If you are running FreeNAS 9.2, you must use the command line to create your mountpoint within the jail first.

    ```sh
    $ mkdir /mnt/music
    ```

## Next step

[[How to install Java in the jail]]