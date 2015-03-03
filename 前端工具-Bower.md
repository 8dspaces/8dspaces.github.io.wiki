## Bower  

Bower是一个客户端技术的**软件包管理器**，它可用于搜索、安装和卸载如JavaScript、HTML、CSS之类的网络资源。

+ **脱机工作**。  
Bower会在用户主目录下创建一个.bower的文件夹，**这个文件夹会下载所有的资源、并安装一个软件包使它们可以离线使用**。如果你熟悉Java，Bower即是一个类似于现在流行的Maven构建系统的.m2仓库。每次你下载任何资源库都将被安装在两个文件夹中 —— 一个在的应用程序文件夹，另一个在用户主目录下的.bower文件夹。因此，下一次你需要这个仓库时，就会用那个用户主目录下.bower中的版本。

+ **可以很容易地展现客户端的依赖关系**。  
你可以创建一个名为bower.json的文件，在这个文件里你可以指定所有客户端的依赖关系，任何时候你需要弄清楚你正在使用哪些库，你可以参考这个文件。

## Install

为了安装bower，你首先需要安装如下文件：

+ Node：下载最新版本的node.js
+ NPM：NPM是node程序包管理器。它是捆绑在nodejs的安装程序上的，所以一旦你已经安装了node，NPM也就安装好了。
+ Git：你需要从git仓库获取一些代码包。 

`$ npm install -g bower`
这行命令是Bower的全局安装，-g 操作表示全局。


包的安装

Bower是一个软件包管理器，所以你可以在应用程序中用它来安装新的软件包。举例来看一下来如何使用Bower安装JQuery，在你想要安装该包的地方创建一个新的文件夹，键入如下命令：

$ bower install jquery
上述命令完成以后，你会在你刚才创建的目录下看到一个bower_components的文件夹，其中目录如下：

    $ tree bower_components/
    bower_components/
    └── jquery
        ├── README.md
        ├── bower.json
        ├── component.json
        ├── composer.json
        ├── jquery-migrate.js
        ├── jquery-migrate.min.js
        ├── jquery.js
        ├── jquery.min.js
        ├── jquery.min.map
        └── package.json
    
    1 directory, 10 files

包的使用

现在就可以在应用程序中使用jQuery包了，在jQuery里创建一个简单的html5文件：

	<!doctype html>
	<html>
	<head>
		<title>Learning Bower</title>
	</head>
	<body>

	<button>Animate Me!!</button>
	<div style="background:red;height:100px;width:100px;position:absolute;">
	</div>

	<script type="text/javascript" src="bower_components/jquery/jquery.min.js"></script>
	<script type="text/javascript">

		$(document).ready(function(){
			$("button").click(function(){
				$("div").animate({left:'250px'});
			});
		});
	</script>
	</body>
	</html>