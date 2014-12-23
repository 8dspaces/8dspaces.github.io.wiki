参考教程： http://www.cnblogs.com/walkingp/archive/2011/03/31/2001628.html

## 基础概念

1. #### 扩展文件

`Chrome`扩展文件以`.crx`为后缀名，在`Google Chrome`扩展官方网站下载安装扩展时，文件被下载到本地安装结束被删除  
`.crx`实际上是一个**压缩文件**，修改后缀为`.zip`就可以查看内部文件了  
![一个扩展程序包含的文件列表](http://pic002.cnblogs.com/images/2011/52253/2011033122063148.png)
  
[一个用于下载crx文件的网站](http://chrome-extension-downloader.com/)

我们可以认为，我们实际上就是写一个Web应用，然后将按照Chrome的规定将一个快捷方式放在Chrome工具栏上。

2. #### Browser Actions（扩展图标）

目的是把新建扩展应用的图标显示在Chrome工具栏。

我们在上面看到一个文件manifest.json，就是使用这个文件来把相应的图标和其他参数注册到Browser Actions。比如下图中就是EverNote的扩展图标。
![扩展图标例子](http://pic002.cnblogs.com/images/2011/52253/2011033122125097.png)

3. #### Page Actions（地址栏图标）

有些扩展的图标不是显示在地址栏的右边，而是显示在地址内部右方，这就是**Page Actions地址栏图标**。
![page action example](http://pic002.cnblogs.com/images/2011/52253/2011033122181015.png)

可以看出上面中有三个Page Actions，标出的是Chrome添加书签，现在你就会发现其实这个也是Chrome的扩展，只不过它是直接内置在Chrome的。

`Page Actions`与`Browser Actions`的区别就是**Page Actions不是随时都是显示的**，必须在特定的页面中这个功能才能使用。因此在开发中注意：**如果不是全部页面中都能使用的功能请使用Page Actions方式**。

4. #### popup弹出窗口

popup属于Browser Actions，当点击图标时出现这个窗口，可以在里面放置任何html元素，它的宽度是自适应的。当然，这个弹出窗口不会被Chrome拦截的

![Popup window](http://pic002.cnblogs.com/images/2011/52253/2011033122263058.png)

5. #### Background Pages后台页面

这个窗口不会显示，它是扩展程序的后台服务，它会一直保持运行。比如在一些**需要数据保存程序中**，如果当前用户关闭popup，就需要Background Pages来进行相应的操作。