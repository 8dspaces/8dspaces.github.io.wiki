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


正常情况下数据处理加载完成状态，这些数据是从本地数据读取的。

![](http://pic002.cnblogs.com/images/2011/52253/2011040122265236.png)

点击“添加新项”，出现输入框，输入文字后回车提交数据：

![](http://pic002.cnblogs.com/images/2011/52253/2011040122300338.png)

添加完成后将数据存储，同时添加DOM元素：

![](http://pic002.cnblogs.com/images/2011/52253/2011040122312433.png)

考虑到功能最简化处理，点击已标为完成的任务，将提示“删除或重置为未完成”：

![](http://pic002.cnblogs.com/images/2011/52253/2011040122333935.png)

以上功能为最核心功能，可以在此基础上进行扩展，比如任务分组，修改任务，任务提醒，网络同步数据等等。

下面开始相应的脚本内容。

为了避免全局变量，使用匿名函数方式，所有事件处理及数据绑定均在此函数中进行，同时定义与jQuery中的$()类似的函数：

    (function(){
        var $=function(id){return document.getElementById(id);}
    })();
建立Tasks对象，定义show()函数和hide()函数，同时存储几个常用的DOM对象。

    var Tasks = {
      show:function(obj){
        obj.className='';
        return this;
      },
      hide:function(obj){
        obj.className='hide';
        return this;
      },
      //存储dom
      $addItemDiv:$('addItemDiv'),
      $addItemInput:$('addItemInput'),
      $txtTaskTitle:$('txtTaskTitle'),
      $taskItemList:$('taskItemList')
    }

其中show()函数和hide()函数均使用了链式调用，每次执行此函数均会返回对象本身，这样对象就可以使用形如类似jQuery书写方式来使用此函数。  

然后注册事件：

    //.....
    //初始化
    init:function(){
        /*注册事件*/
        //打开添加文本框
        Tasks.$addItemDiv.addEventListener('click',function(){
            Tasks.show(Tasks.$addItemInput).hide(Tasks.$addItemDiv);
            Tasks.$txtTaskTitle.focus();
        },true);
        //回车添加
        Tasks.$txtTaskTitle.addEventListener('keyup',function(ev){
            var ev=ev || window.event;
            if(ev.keyCode==13){
                //TODO:写入本地数据
                Tasks.AppendHtml(task);
                Tasks.$txtTaskTitle.value='';
                Tasks.hide(Tasks.$addItemInput).show(Tasks.$addItemDiv);
            }
            ev.preventDefault();
        },true);
        //取消
        Tasks.$txtTaskTitle.addEventListener('blur',function(){
            Tasks.$txtTaskTitle.value='';
            Tasks.hide(Tasks.$addItemInput).show(Tasks.$addItemDiv);
        },true);
        //TODO:初始化数据，加载本地数据，生成html          
    },
    //....
    其中待完成部分为我们下一节将重点计到的html5的本地存储功能。再定义数据操作部分，先写上空白函数：
    
    //....
    //增加
    Add:function(){
        //TODO
    },
    //修改
    Edit:function(){
        //TODO
    },
    //删除
    Del:function(){
        //TODO
    },
    //...

还需要初始化此函数使其执行并让匿名函数执行：

    (function(){
        var Tasks = {
    //***
        }
        Tasks.init();
    })();

本阶段全部代码： 

    (function(){
        var $=function(id){return document.getElementById(id);}
        var Tasks = {
            show:function(obj){
                obj.className='';
                return this;
            },
            hide:function(obj){
                obj.className='hide';
                return this;
            },
            //存储dom
            $addItemDiv:$('addItemDiv'),
            $addItemInput:$('addItemInput'),
            $txtTaskTitle:$('txtTaskTitle'),
            $taskItemList:$('taskItemList'),
            //初始化
            init:function(){
                /*注册事件*/
                //打开添加文本框
                Tasks.$addItemDiv.addEventListener('click',function(){
                    Tasks.show(Tasks.$addItemInput).hide(Tasks.$addItemDiv);
                    Tasks.$txtTaskTitle.focus();
                },true);
                //回车添加
                Tasks.$txtTaskTitle.addEventListener('keyup',function(ev){
                    var ev=ev || window.event;
                    if(ev.keyCode==13){
                        //TODO:写入本地数据
                        Tasks.AppendHtml(Tasks.$txtTaskTitle.value);
                        Tasks.$txtTaskTitle.value='';
                        Tasks.hide(Tasks.$addItemInput).show(Tasks.$addItemDiv);
                    }
                    ev.preventDefault();
                },true);
                //取消
                Tasks.$txtTaskTitle.addEventListener('blur',function(){
                    Tasks.$txtTaskTitle.value='';
                    Tasks.hide(Tasks.$addItemInput).show(Tasks.$addItemDiv);
                },true);
                //TODO:初始化数据，加载本地数据，生成html          
            },
            //增加
            Add:function(){
                //TODO
            },
            //修改
            Edit:function(){
                //TODO
            },
            //删除
            Del:function(){
                //TODO
            },
            AppendHtml:function(title){
                var oDiv=document.createElement('div');
                oDiv.className='taskItem';
                var oLabel=document.createElement('label');
                oLabel.className= 'on';
                var oSpan=document.createElement('span');
                oSpan.className='taskTitle';
                var oText=document.createTextNode(title);
                oSpan.appendChild(oText);
                oDiv.appendChild(oLabel);
                oDiv.appendChild(oSpan);
                //注册事件
                oDiv.addEventListener('click',function(){
                    //TODO
                },true);
                Tasks.$taskItemList.appendChild(oDiv);  
            },
            RemoveHtml:function(){
                //TODO
            }
        }
        Tasks.init();
    })();