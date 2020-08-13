# 8.13 docker
## 1. docker运行时,如何多开一个终端进入?  
答:可以使用docker exec 在运行的docker里执行命令:  
`docker exec -it b804fa97d7f5  /bin/bash`    
# 8.11   
## 1. 如何格式化 curl 返回的json?  
```
1.1 curl xxxx -s | python -m json.tool  // -s 是省略 curl打印的统计结果  
1.2 curl xxxx -s | jq .  //需要先安装 jq  
1.3 npm install -g json  
    curl xxxx -s | json  
```
# 8.7   
## 1. 闭包, 匿名函数  
闭包:说白了就是函数的嵌套,内层的函数可以使用外层函数的所有变量,即使外层函数已经执行完毕.  
闭包的参数和执行时间不同,一定要注意.  
https://segmentfault.com/a/1190000018689134  
### 1.1 普通函数和匿名函数的区别  
参数传递区别不大,只是调用方面,匿名函数需要通过一个包装对象`func1.f` 来调用,   
这个过程通过rbx进行二次寻址来完成调用.  所以理论上匿名函数性能比普通函数要差.  


# 8.6     
## 1 go语言函数支持"命名结果参数"  
Go 函数的返回值或结果 “形参” 可被命名，并作为常规变量使用，就像传入的形参一样。 命名后，一旦该函数开始执行，它们就会被初始化为与其类型相应的零值； 若该函数执行了一条不带实参的 return 语句，则结果形参的当前值将被返回。  
由于被命名的结果已经初始化，且已经关联至无参数的返回，它们就能让代码简单而清晰。 下面的 io.ReadFull 就是个很好的例子：  
 `func ReadFull(r Reader, buf []byte) (n int, err error) {} `

## 2 redis 的zset在score 相同时，默认是按字典排序的，如何使用自定义排序？  
答：score相同时, redis默认按字典排序, 如果希望按时间排序, 可以将 uint(score) 按如下方式改造  
- 按时间倒序: 改成 float(score . timestamp)  
- 按时间正序: 改成 float(score . (maxtimestamp - timestamp))  
  
## 3 Go语言的"逃逸分析": 为什么函数可以返回一个局部变量的地址?   
Go逃逸分析最基本的原则是：如果一个函数返回对一个变量的引用，那么它就会发生逃逸    
简单来说，编译器会根据变量是否被外部引用来决定是否逃逸：  

- 如果函数外部没有引用，则优先放到栈中; // 注意,这里是优先,不是必定  
- 如果函数外部存在引用，则必定放到堆中;  
针对第一条，可能放到堆上的情形：定义了一个很大的数组，需要申请的内存过大，超过了栈的存储能力。  
```
func NewFile(fd int, name string) *File {    
    f := File{fd, name, nil, 0}    
    return &f  // 这里不会像C，报错段错误提示。而是可以正常使用 f的地址.    
}  
```  
* c/c++中,局部变量是分配在栈里的,函数返回时栈被回收,所以不能返回局部变量的地址.  
如果要返回地址,只能是在堆里分配的地址.    
* Go语言会自动决定把一个变量分配在堆上还是栈上,无论是普通变量,还是new变量, 编译器都会做"逃逸分析".  
* 逃逸分析主要依据的是变量的作用域, 即便是new一个局部变量,如果作用域没有逃出函数范围,也会分配在栈上.  
https://segmentfault.com/a/1190000021584903   

`go build -gcflags '-m -l' main.go  可以查看变量逃逸情况`
  
## 4 Go的两种分配原语 make 和 new 有何区别?    
make 只用于切片,映射,通道,并且不返回指针.  
new 返回指针, 下面的例子可以阐明两者的区别:  
```
var p *[]int = new([]int) // 分配切片结构: *p == nil, 很少用到
var v []int = make([]int, 100) // 切片v现在引用了一个具有100个int元素的新数组
没必要的复杂用法:
var p *[]int = new([]int)
*p = make([]int, 100, 100)
常规用法:
v := make([]int, 100)
```
## 5 go的数组和C的区别是什么?
在Go中,  
1. 数组是值.将一个数组赋值给另一个,会复制其所有元素    
2. 将数组作为函数参数,它将会接收到该数组的一个副本,而非指针.   
3. 数组的大小是其类型的一部分,所以类型[10]int 和 [20]int 是不一样的.  
数组的值属性很有用,但代价昂贵,如果想要C那样的行为和效率,可以传递指向该数组的指针:  
  `a [10]int;  func(&a)`  
但这不是Go的习惯用法, 切片才是.  

## 6 Go 中的大部分数组编程都是通过切片来完成的。  
https://learnku.com/docs/effective-go/2020/data/6243   

## 7 映射 map  
切片和映射都是引用类型，如果将映射传入函数，并且修改了该映射的内容，那么这个修改对调用者同样可见。    
map有两种返回值的用法，一个返回值和两个返回值, 比如,  
`m := map[string] int  `
`i := m["test"], 如果不存在则返回int的默认值 0`    
如何区分不存在和0呢? 用两个返回值的:  
 `i, ok := m["test"];  // 如果存在,那么ok == true; 如果不存在,则 ok == false   `

## 8 打印, fmt   
%v 可以打印任意类型的值,包括map,切片等    
`i := 10; log.Printf("%v %T\n", &i, &i); 可以打印指针的地址`    
若想自己控制 %v 的打印方式, 只需要为该类型实现一个  String() string 的签名方法即可:  
```
func (t *T) String() string {  
    return fmt.Sprintf("%d/%g/%q", t.a, t.b, t.c)  
}   
fmt.Printf("%v\n", t) 就会自动调用上面这个方法  
```
  
# 8.5  
## 1 如何导入当前项目下的包?  
答: 跟其他语言一样: import  "./models/entitys" //当前目录下的entitys  
当然也可以把写好的组件放入$GoPath的src中，这样就不需要关心目录是哪一层，只需要类似这样调用就好了：  
import  "myproject/controllers" //这里就是自己项目的名字+包名   
https://studygolang.com/articles/9273  

# 8.3  
## 1 如何读取 post 数据, 以及怎么用json解析请求数据?
```
data, _ := ioutil.ReadAll(req.Body)  // 请求数据放在 req.Body里, 直接用 ioutil.ReadAll 读即可
req.Body.Close()
var g gift
err := json.Unmarshal([]byte(data), &g)
```
要注意的是 结构体 gift 里的需要解析的字段首字母一定要是大写的,否则json.Unmarshal会忽略该字段:    
```
type gift struct {  
  AuthorID string  
  Worth    string  
  Time     string  
}  
```
并且对post请求参数里的大小写不敏感,比如下面的数据也能正常解析:  
　`　{"tIme":1234,"auThorID":345}`

## 2 redis   
```
　　sudo apt install redis-server  
　　redis-server //启动server  
　　redis-cli    //用客户端访问  
```
## 3 mongodb  
　　https://www.cnblogs.com/shileima/p/7823434.html
