## go-collection

* https://github.com/jiujuan/go-collection


## go test flag: flag provided but not defined

flag.Parse() is being called before your flag is defined.

You have to make sure that all flag definitions happen before calling flag.Parse(), usually by defining all flags inside init() functions.

## go not support cyclic dependency

As the compiler so nicely said, Go doesn't allow cyclic dependencies, and unlike C++ there are no forward declarations tricks to be done here.

if you have a state where: A imports B AND B imports A

it measns you need to move whatever they share between them to package C, and do: A imports B, C AND B imports C

and everyone's happy!

or in your example, add a file called dalu/myproject/gv/gv.go and in it define this GV. Then import it in both main and subpackage

换言之，定义一个公共的配置文件，然后使用者 import 即可

## global variable define


It is better to use the init function for initialisation of global variables. It also will be processed only once even in multiply includes of this package.

	package main
	
	import (
	        "fmt"
	)
	
	var Global string 
	
	func init() { 
	        Global = InitApp()
	}
	
	func main() {
	    fmt.Println(Global)
	}
	
	func InitApp() (string) {
	        return "myvalue"
	}

## gob: decoding into local type *map[uint64][]uint8, received remote type

错误原因：A版本的客户端写数据，B版本的服务端读数据导致