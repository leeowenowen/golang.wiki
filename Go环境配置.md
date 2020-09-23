#### GO环境变量设置

在.bashrc中加入    
`export GORROT=/usr/local/go`    
`export GOPATH=/path-to-your-local-go-path`

#### GO文件引用
相同目录下直接引用，但需要build的时候将src go文件都加入编译。
其他目录下使用`import包引用`, 路径是相对于GOPATH的路径