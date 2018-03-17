# The Shell, Common and useful commands
The karaf shell is very similar to the bash shell. As such you can use:

 * the __tab__ key to autocomplete (double pressing will show all the options)
 * __up__ and __down__ arrow keys to navigate in your history
 * __ctr+r__ combination will allow you to search the browsing history
 * __|__ or pipes will enable you to feed the output of one command to the input of another
 * __ctr+d__ ends current input. If pressed on the root shell it will end it and karaf with it (unless karaf is running as a system service).
 * __ctr+c__ ends current command.

## karaf commands

### help
Lists all available commands, and some synopsis about each.

### grep
filters the input with the regular expression provided as argument

### log
Shows the log. 

Use the sub comand :tail to show the log in real time.

### list
List all the bundles and their state.

## karaf feature subcommands

### list

### install

### repo-add

## universAAL commands

