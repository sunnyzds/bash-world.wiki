[[Original]](https://www.cyberciti.biz/tips/debugging-shell-script.html)

### -x option to debug a bash shell script
Run a shell script with -x option.
* `$ bash -x script-name`
* `$ bash -x domains.sh`
### Use of set builtin command
* `set -x : Display commands and their arguments as they are executed.`
* `set -v : Display shell input lines as they are read.`
### You can use above two command in shell script itself:

`#!/bin/bash`  
`clear`  
`# turn on debug mode`  
`set -x`  
`for f in *`  
`do`  
  `file $f`  
`done`  
`# turn OFF debug mode`  
`set +x`  
`ls`  
`# more commands`  
