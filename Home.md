8.5  
1 如何导入当前项目下的包?  
答: 跟其他语言一样: import  "./models/entitys" //当前目录下的entitys  
https://studygolang.com/articles/9273  

8.3  
1 如何读取 post 数据, 以及怎么用json解析请求数据?

	`data, _ := ioutil.ReadAll(req.Body)  // 请求数据放在 req.Body里, 直接用 ioutil.ReadAll 读即可`
	`req.Body.Close()`
	`var g gift`
	`err := json.Unmarshal([]byte(data), &g)`
要注意的是 结构体 gift 里的需要解析的字段首字母一定要是大写的,否则json.Unmarshal会忽略该字段:    
　　　　type gift struct {  
　　　　　　AuthorID string  
　　　　　　Worth    string  
　　　　　　Time     string  
　　　　}  
并且对post请求参数里的大小写不敏感,比如下面的数据也能正常解析:  
　　{"tIme":1234,"auThorID":345}

2 redis   
　　sudo apt install redis-server  
　　redis-server //启动server  
　　redis-cli    //用客户端访问  
3 mongodb  
　　https://www.cnblogs.com/shileima/p/7823434.html
