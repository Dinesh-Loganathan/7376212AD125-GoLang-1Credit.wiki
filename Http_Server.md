## Create a http_server directory in the VS code application.
## In that directory Create a file named as "**main.go**"

### Run the comand in that http_server directory "**go mod init hellogohttp/m/v2**" to create a mod file.

![image](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/5e71d896-9d54-42e0-a272-53f17c0a35ab)


### In "main.go" file:

```
//We want to declare the package.
//package decleration:

package main

//Import Packages :
//fmt - format package (formatting input & output)
//log - logging package
//net/http - create http servers.

import (
	"fmt"
	"log"
	"net/http"
)

//The program starts with the main function
//HandleFunc() used to handle the function to request which are in the path
//w-write
//r-read
//

func main() {

	http.HandleFunc("/hello", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hello, World!")
	})
	http.HandleFunc("/name", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Dinesh L")
	})
	http.HandleFunc("/regno", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "212AD125")
	})
	http.HandleFunc("/dept", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "AI&DS")
	})
	http.HandleFunc("/color", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Black")
	})
	fmt.Printf("Server running (port=8080), route: http://localhost:8080/hello\n")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}
}

```
### Output Running in http server port '8080'.

![image](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/c155d6f2-cf2c-41f7-86d6-899d2a41232e)


### In PostMan use get method to read the data in the path.

![image](https://github.com/Dinesh-Loganathan/7376212AD125-GoLang-1Credit/assets/114507602/3e10ac75-3593-4515-ac1d-cf4ac06b5f55)

