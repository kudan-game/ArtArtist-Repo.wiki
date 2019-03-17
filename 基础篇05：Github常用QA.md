### 1.git fetch与git pull的区别

![git fetch与git pull](https://raw.githubusercontent.com/wiki/kudan-game/second-experiment/image/git.jpg)

可以简单的概括为：

`git fetch`是将远程主机的最新内容拉到本地，用户在检查了以后决定是否合并到工作本机分支中。

而`git pull` 则是将远程主机的最新内容拉下来后直接合并，即：`git pull = git fetch + git merge`，这样可能会产生冲突，需要手动解决。

完整内容请看这篇：<https://blog.csdn.net/qq_36113598/article/details/78906882>

另外一篇文章介绍的也不错：<https://blog.csdn.net/weixin_41975655/article/details/82887273>

****

