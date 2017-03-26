## bug/watch
### method: POST
### req
- time： 当前时间
- message： window.onerror里的message参数
- source： window.onerror里的错误源
- pageUrl： 当前页面地址
## bug/list
### method: GET
### req
### res
- errorPage: String, // 报错的页面
- refferPage: String, // 报错的页面的上一个页面
- message: String, // window.onerror函数里的message
- error: String, //  报错的堆栈信息
- ua: String, // 报错页面的user-agent
- time: Date // 报错的时间

