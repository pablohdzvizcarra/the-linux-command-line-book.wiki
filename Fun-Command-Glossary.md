# Command Glossary

* pwd (print working directory): prints the path for the current working directory.
* ls: used to print the list of contents inside a directory.
* cd (change directory): used to change to another directory, we can use an absolute or relative pathname.
* file: used to determinate the file type of a file.
* less: used to see text file contents.
* mkdir: create a new directory.
* cp: copy files and directories.
* mv: move files and directories.
* rm: remove files and directories.
* ln: create hard and symbolic links.
* type: displays the type of the command.
* which: display the location of the executable to execute in the command.
* help: shows help documentation about the built-in commands.
* man: displays the manual page for the command.
* apropos: display appropriate commands
* whatis: display one-line manual page description
* info: work as man command, but offers a general view of the linux documentation.
* alias: this command is used to create our own commands, like creating a command that makes a curl request, also can be used to list all available alias commands in out system.
* cat: concatenate and print files -- This command is used to print standard input in standard output example: we wan to print in the terminal the content of the data.csv file, so the standard input in this case is the data.csv file and the standard output which the cat command sends the content of the data.csv file is the same terminal.
* sort: sort the content of a standard input into standard output -- you can use this command to sort the content of a file data.txt to standard input (the same terminal).
* uniq: remove duplicate lines in an input file -- this command is used to remove duplicate data in a standard input (file), to remove the duplicate lines, these lines needs to be sorted because remove only adjacent elements, this command send the result by default to standard output.   
* wc: prints the number of lines, words and size of the given standard input, that can be the output of another command or a file.
* grep: search in the standard input for the given regular expressions. With grep you can find text patterns in a file.
* head: with this command you can view the head of a standard input like a file, by default the head command display the first 10 lines of the input.
* tail: with this command you can view the tail of a stdin like a file, by default the tail command displays only the last ten lines, another interesting thing about this command is that you can view in real time when more data is added to the file with the -f option.
* tee: copies stdin to stdout, normally this command is used to debug the intermediate steps in a pipeline because you can use the command to copy the input from another command and save this input into a file before send this input to another command. 
* history: show the history of commands insert in the shell, by default bash store the last 1000 commands inserted in this file.
* clear: clean the current screen to delete the old text in the terminal.
* id:
* chmod:
* umask:
* su:
* sudo:
* chown:
* chgrp:
* passed:

## Networking

* ping: This command is a tool for checking the network connectivity with a server. It works by sending a special packet, called ICMP ECHO_REQUEST, to the operating system and waiting for a response.
* traceroute: List all the traffic required to get from the local system to the host.
* ip: this command interacts with the kernel approaching the full range of networks features that modern Linux has, it's a multipurpose network configuration tool.
* netstat: this command is used to examine various network settings and statistics.
* ftp: command used to create a FTP (File Transfer Protocol) session with a server to download files.
* wget: this command is used to download files from the internet.
* ssh: creates a Secure Shell connection with the server.
* scp: secure copy, copy files from a remote system to the local host with a secure connection.
* sftp: works like the ftp command but creating a secure tunnel between the client and the server. This command doesn't require that the remote server has a FTP server installed, this command interacts with the SSH server installed in the remote server.  

## Search Files

* locate: search for files in the pathnames database, this command can be used with regular expressions.
* find:  