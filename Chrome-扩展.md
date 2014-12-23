参考教程： http://www.cnblogs.com/walkingp/archive/2011/03/31/2001628.html

## 基础概念

#### 1. 扩展文件

`Chrome`扩展文件以`.crx`为后缀名，在`Google Chrome`扩展官方网站下载安装扩展时，文件被下载到本地安装结束被删除  
`.crx`实际上是一个**压缩文件**，修改后缀为`.zip`就可以查看内部文件了  
![一个扩展程序包含的文件列表](http://pic002.cnblogs.com/images/2011/52253/2011033122063148.png)
  
[一个用于下载crx文件的网站](http://chrome-extension-downloader.com/)

我们可以认为，我们实际上就是写一个Web应用，然后将按照Chrome的规定将一个快捷方式放在Chrome工具栏上。

#### 2. Browser Actions（扩展图标）

目的是把新建扩展应用的图标显示在Chrome工具栏。

我们在上面看到一个文件manifest.json，就是使用这个文件来把相应的图标和其他参数注册到Browser Actions。比如下图中就是EverNote的扩展图标。  
![扩展图标例子](http://pic002.cnblogs.com/images/2011/52253/2011033122125097.png)

#### 3. Page Actions（地址栏图标）

有些扩展的图标不是显示在地址栏的右边，而是显示在地址内部右方，这就是**Page Actions地址栏图标**。  
![page action example](http://pic002.cnblogs.com/images/2011/52253/2011033122181015.png)

可以看出上面中有三个Page Actions，标出的是Chrome添加书签，现在你就会发现其实这个也是Chrome的扩展，只不过它是直接内置在Chrome的。

`Page Actions`与`Browser Actions`的区别就是**Page Actions不是随时都是显示的**，必须在特定的页面中这个功能才能使用。因此在开发中注意：**如果不是全部页面中都能使用的功能请使用Page Actions方式**。

#### 4. popup弹出窗口

popup属于Browser Actions，当点击图标时出现这个窗口，可以在里面放置任何html元素，它的宽度是自适应的。当然，这个弹出窗口不会被Chrome拦截的
  
![Popup window](http://pic002.cnblogs.com/images/2011/52253/2011033122263058.png)

#### 5. Background Pages后台页面

这个窗口不会显示，它是扩展程序的后台服务，它会一直保持运行。比如在一些**需要数据保存程序中**，如果当前用户关闭popup，就需要Background Pages来进行相应的操作。

## 自己动手写一个扩展

我们以一个简单的任务管理程序来一步步讲解。

![Extension Example](http://pic002.cnblogs.com/images/2011/52253/2011033122363927.png)  
上图是界面实现，我们首先完成界面的显示部分，首先建立一个新文件夹，以扩展应用的名称为标题，我们这里的应用叫做MyTaskList。然后把找一个图标文件，放到文件夹中，也可直接右键下载我的这个图标：

![logo](http://pic002.cnblogs.com/images/2011/52253/2011033122392673.png)  

图标文件不要小于19px*19px，但最好也不要超过这个尺寸，虽然大图它会自适应，但会使得应用文件变大。然后完成和未完成状态的两个图标放到资源文件中，可以建立任意文件夹放进去，因为CSS文件把定义它们的路径。

建立manifest.json来定义我们程序配置：

    {  
      "name": "MyTaskList",  
      "version": "0.9.0",  
      "description": "Management my everyday's task lists.",  
      "browser_action": {  
        "default_icon": "icon.png" ,
        "default_title": "My Task List",
        "default_popup": "popup.html"
      }  
    } 

其中name代表应用程序名，version代表版本号，description代表功能描述。这些在安装扩展后就能看到，见下图：

![](http://pic002.cnblogs.com/images/2011/52253/2011033122483227.png)  

browser_action代表扩展图标段显示，它会定义图标地址、标题（也就是鼠标悬停提示）和默认的popup页面。我们这里定义的popup页面为popup.html。

接下来开始定义popup.html显示，它不需要使用<html>、<head>和<body>标签，可以直接写上样式、脚本和html。我们的popup.html源码为：

    <style type="text/css">
    *{margin:0;padding:0;}
    body{color:#333;overflow: hidden;margin: 0px;padding:5px;background: white;font-size:12px;}
    img{margin:0 4px;}
    #addItemDiv{color:#ccc;}
    .hide{display:none;}
    .show{display:block;}
    .taskItem{cursor:pointer;}
    input{width:100%;}
    label.on{width:12px; display:inline-block; height:12px; background:url(images/bg_task_on.gif) no-repeat 0px 2px;}
    label.off{width:12px; display:inline-block; height:12px; background:url(images/bg_task_off.gif) no-repeat 0px 2px;}
    </style>
    <div id="newItem" class="gray">添加新项</div>
    <div id="addDiv" class="hide"><input type="text" id="txtTitle" /></div>
    <div id="taskItemList">
    <div class="taskItem">
        <label class="on"></label><span class="taskTitle">新任务</span>
    </div>
    <div class="taskItem">
        <label class="off"></label><span class="taskTitle">已完成任务</span>
    </div>
    </div>

这样我们文件就已经建立完成，文件列表如下：
![](http://pic002.cnblogs.com/images/2011/52253/2011033123040614.png)  

现在就可以先尝试把它打包装到自己的Chrome里。

首先打开Chrome-工具-扩展程序，展开开发人员模式，打到“打包扩展程序”按钮：
点击“打包扩展程序…”，弹出打包选择文件窗口，在扩展程序根目标中找到我们建立的文件夹，私有密码文件第一次不用选择：
点击确定，它会在根文件夹同一级生成MyTaskList.crx和MyTaskList.pem，MyTaskList.pem是程序签名文件，在新版本的开发中还需要这个文件，不要删除它。把MyTaskList.crx拖进Chrome窗体内，就会把这个应用MyTaskList安装在Chrome里。


## 为html添加行为

