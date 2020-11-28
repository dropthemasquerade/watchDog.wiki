1. to make sure if we can execute a command, we can using `exec.LookPath`.

```
package main


import (
	"log"
	"fmt"
	"os/exec"
)

func main(){
	path , err := exec.LookPath("ls")
	if err != nil {
		log.Fatal(err)
	}

	fmt.Printf("the path =%q\n", path)

	invalid , err := exec.LookPath("invalid")
	if err != nil {
		log.Fatal(err)
	}

	fmt.Printf("the path =%q\n", invalid)
}
```

```
the path ="/bin/ls"
2020/11/29 01:59:04 exec: "invalid": executable file not found in $PATH
Process finished with exit code 1
```
