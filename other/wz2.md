::: tip 文献
笔记 果汁 🍹
:::
## git忽略文件上传 笔记 

::: tip
1、
首先在你git所管理文件夹根目录下,创建一个名为 .gitignore 的文件,
注意
这种方式对已经提交到git上面的文件是无法奏效的,例如在.gitignore这个文件存在前,

.project这个文件已经托管提交给git了,

那后面在.gitignore这个文件里添加.project表示忽略这个文件也不行,

git依然会帮我们提交这时候需要用到第二种方法。

2、
忽略某个已经托管给git的文件,防止二次提交
这种情况适用于,每个人修改了项目的配置,但是这个是临时的,只适用于自己本地的情况,不可提交给大家公用时,需要这么做。
复制代码

执行命令将文件加入不提交队列
git update-index --assume-unchanged 你的文件路径

执行命令将文件取消加入不提交队列
git update-index --no-assume-unchanged 你的文件路径

:::
<style>
	@media (min-width: 1024px) {
		.imgBox {
			width: 350px;
		}
	}
	
</style>