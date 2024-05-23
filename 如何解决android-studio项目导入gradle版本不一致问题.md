1、导入项目后，开始下载不同版本的gradle,这时关闭android studio,返回项目文件夹，打开如下所示文件：
![image](https://github.com/professorJj/-/assets/170102215/368db752-090c-4a2c-906c-a566c216c418)
将文件中的gradle文件改为自己本地安装过的gradle版本（注意不仅改x.x.x,还要改后面的bin,比如这个工程原来的版本是5.x.x-all,我的本地gradle版本是7.3.3-bin,不然无法正常导入）

2、再打开以下文件，更改插件版本：
![image](https://github.com/professorJj/-/assets/170102215/5846f214-7b46-455c-8792-ececff3ec595)
（注意插件版本和gradle版本不一致，要提前搜索与你自己本地Gradle版本相匹配的插件版本，比如我的gradle版本是7.3.3,匹配的插件版本是7.1.0）