## 本篇介绍如何在Unity中首次关联并初始化github的repo
****
1. 准备工作
* [下载GitHubDesktop](https://desktop.github.com/)，并安装GitHub Desktop工具。
* [下载GithubForUnity](https://unity.github.com/)，备用。

2. 在Github中新建立一个存储库，选择初始化`Readme.md`，添加`.gitignore`文件。

3. 打开并登陆GitHub Desktop -> `Clone Repository` ：选择要克隆的github存储库，并设置一个Local Path用于存放这个存储库（不需要提前创建），例如：`C:\GitHub\second-experiment`。点击`clone`完成关联repo。

![image](https://raw.githubusercontent.com/wiki/kudan-game/second-experiment/image/clone.JPG)

4. 在新目录创建Unity工程（或将已有的Unity工程拷贝至当前目录），并将.gitignore文件复制一份到工程主目录中。观察GitHub Desktop中的`changes`，全部提交至`master`，然后推送至远端`origin`，完成Unity工程在Github上的初始化。

5. 用Unity打开当前工程，在Unity打开的状态下运行`GithubForUnity.unitypackage`，导入github插件同样可以在Unity中完成类似GitHub Desktop的操作。（需要设置Github用户及远端repo地址）
 

****

*The End*






