Welcome to the Code_Dump wiki!

“./” - sets the attention to the current file
“.sh” - shell file
“chmod +x” - increases permissions
“ls” - views current situation/status
	“-l” views current permissions
“touch” - creates
“mkdir” - makes a directory
“pwd” - views current location
“cat” - can display the contents of a file. “./” can be used to specify fil that normally can’t be 
	read, such as a file named “-” (which fails with just “cat -”).
	can also combine text files, with “cat [file 1] [file 2] [file 3] … [file x] > [file x + 1]”
“for” - creates a loop, allows functions to repeat within “do” and “done”’
“if” - sets a condition
Modulo Operation - A / B = C (Remainder D). The solution to the Modulo Operation is D.
“while” - sets a condition where if it is met (“true”), some other action is done; the opposite is 
	“false.”
“rm” - removes something
	“rmdir” - removes a directory
“mv” - can either rename or move a file
“cp” - move file(s) to a new location
“git” - prefix for all GitHub commands
“ssh” - command to log into a system using SSH. Format: ssh [server name] -l [username] -p
	[port].
	“-i” is used to identify the file containing a key, which will allow a new connection to be 
	made; “-i [file]”
“file” - can determine the format of a file
“du” - stands for disc usage, can determine the size of a file. “-h” specifies the sizes (byte, 
	gigabyte, megabyte, etc.), “-a” displays all files.
\ - “\” is used to deal with spaces. For example, “an annoying space” can be read as
	“an\ annoying\ space” (a “\” is placed before every space).
“find” - displays all files in the current directory, including hidden ones
“man” - displays all possible parameters of any command. “/[word]” can search for [word].
“grep” - displays all matching results in the form of lines within a file; “grep [phrase] [file]”
“2>” - redirects to a second channel, can be used with “/dev/null” to send those things to 
	/dev/null, where it goes away.
“sort” - sorts all lines of a text file in alphanumeric order
	“uniq” - can report or filter out repeated lines. “-u” lists unique lines only.
“strings” - converts lines to printable characters
“base64” - encodes text to base64 format; “-d” decodes base64 to regular text
“xxd” - converts text to or from a hex dump; “-r” reverts back to binary
Compressing and decompressing commands care about the suffix; for most other commands, the suffix doesn’t matter.
“tar,” gzip,” “bzip2” - compresses a file to those file formats. “-d” decompresses for “gzip” and 
	“bzip2.” For “tar” specifically, the “-xvf” command is used, “x” for the tar property, “v” 
	for verbose (meaning showing the process), and “f” for specification.
“telnet” - used to communicate with other hosts and connect to them
“ln” - creates a symbolic link between files, without any specification “ln” creates a hard link
	“-d” - creates a soft link
“codesign” - used to create or manipulate signatures. “-s,” “-d,” “-v,” or “-h” must be used and a 
	“-” must be used after all flags.
“unzip” - used to unzip Zip archived files
“sed” - can find and replace, insert, and delete
	replace: “sed ‘s/[existing phrase]/[replacement phrase]/’”
	add to beginning: “sed ‘s/^/[new phrase]/”
	add to end: “sed ‘s/$/[new phrase]/”
“ps” - lists currently running processes
“awk” - a much more advanced “echo”
	ex. “awk ‘/[phrase]/{getline; print}’ [location]” is used to fetch lines that match a specific 
	phrase. It can be set equal to a variable be enclosing the command with a grave (`).
“tail” - outputs the “tail,” or last section of a file (default 10 lines)