1. 在编译devel时报错如下：
make build
go build -ldflags "-extldflags -static" "-ldflags=-X main.Build=88dca53e5c6ecc705139700375cdb16ad3a3675b" github.com/go-delve/delve/cmd/dlv
# github.com/go-delve/delve/cmd/dlv
/pub/penglj/app/go/pkg/tool/linux_amd64/link: running gcc failed: exit status 1
/usr/bin/ld: /tmp/go-link-123588465/000008.o: unrecognized relocation (0x2a) in section `.text'
/usr/bin/ld: final link failed: 错误的值
collect2: 错误：ld 返回 1
解决办法：更新一下 yum update binutils (可能是gcc与ld版本不匹配）
参考 https://blog.csdn.net/daxiang10m/article/details/93190949