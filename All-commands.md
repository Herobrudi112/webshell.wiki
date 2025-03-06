# All commands
This article will explain you all currently available commands and there function.
Sorted alphabetically.

### `browser <url>`
Tries to add a iFrame to the stdout showing the specified site.
> This command is known to not work properly due to browsers restricting crosssite loading using [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)

### `cat <filename>`
Shows you the content of the file specified.

### `cd <directory>`
Lets you change the current directory.

### `clear <directory>`
Clears the terminal.

### `|`-operator
Normally this symbol is used to pipe the stdout of one command into stdin from another one.
In this case however it just runs both commands after eachother.

### `echo <text>`
Prints the given text.

### `exit`
Ends the session leaving you in a unresponsive site.
A refresh of the site is now required.

### `exportfs`
Exports the current filesystem to a json file.
> packages installed via winst are currently NOT exported!

### THIS IS NOT DONE AND THE BELOW COMMANDS WILL BE ADDED NICELY SOON(tm)

                help - Display this help message
                importfs - imports the json filesystem
                ls - List directory contents
                mkdir <directory> - Create a new directory
                nano <filename> - Edit a file
                neofetch - displays system information
                ps - displays the current processes
                pwd - Show current path
                python - run python code!
                random [max] - generates a random number between 0 and max
                rm - deletes files
                sl - most important command ever!
                touch <filename> - Create a new file
                tree - Display directory structure
                uptime - displays the current uptime in seconds
                wget <URL> - download files from the internet
                winst <repo|list|info|install|uninstall> [args] - Install a program!