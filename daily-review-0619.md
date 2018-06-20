# 每日优质内容复盘-2018.6.19

## 【重要通知】
**@雅珣班长：** 
> 好像还有同学不知道怎么在pc端听课？
> 👉https://shimo.im/docs/GzSwm4l2IhUKrzqv/ 点击链接查看「怎样在PC端听课？」，或复制链接用石墨文档 App 打开
> 
## 【优质课程资源】
伙伴们可以分享一些优质课程资源，我们会在这个环节跟大家分享
- **@王子卓-上海-joewang2018** [教程 | Solidity 中 revert(), assert() 和 require() 的使用方法](https://ethfans.org/posts/when-to-use-revert-assert-and-require-in-solidity) 
- **@费进** [未来世界的运转方式？智能合约的真相]
（https://m.xiaoyunquegroup.com/#/content/show/5b28f40bfe2d462bdbb3d096）
- **@吕其坤** [三式记账法]
（https://www.jianshu.com/p/746e73c928ba?utm_campaign=haruki&utm_content=note&utm_medium=reader_share&utm_source=weixin）

## 【课程答疑】
#### Q1: @钟晓宏-深圳-HiZhongxh:updateEmployeeAddr(address oldAddr, address newAddr),unexpected token X in json,用两个地址作为参数，就会报上面的错,好像是JS解析错误了，但是不知道为什么？updateEmployeeAddr(address oldAddr, uint none, address newAddr) 这样就可以了.有人知道是怎么回事吗？
- **@姜天宠-助教: ** remix对于不打引号的值会作为int处理，加引号才算bignumber。这里int指js的int，地址明显超范围。类似的输入一个超大int256数也要加引号。当然solidity源代码中是不用加引号的，在remix调用的时候就都加上引号吧，不然有时候会报诡异的错.


