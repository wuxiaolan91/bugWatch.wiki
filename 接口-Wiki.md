## api/bug/watch
### method: GET
### req
- time：String 当前时间 ( new Date )
- message： String window.onerror 里的 message 参数
- source： String window.onerror 里的 source 字段
- pageUrl：String 当前页面地址
- [error]: String window.onerror 里 error.stack
- [errorType]: String window.onerror 里 error.name
## api/bug/list
### method: GET
### req
none
### res
返回数组， 数组里多个 bug 对象。
#### bug 对象具体字段
- errorPage: String,  报错的页面
- refferPage: String,  报错的页面的上一个页面
- message: String,  window.onerror函数里的message
- error: String,   报错的堆栈信息
- ua: String,  报错页面的user-agent
- time: Date  报错的时间

## api/user/login 登录接口
### req
- name: String,
- password: String
### res
成功的话返回一个数组。
失败的话返回一句提示登录不成功的文案。
