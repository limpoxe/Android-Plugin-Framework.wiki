如何在宿主程序中安装一个插件？
  
        通过调用PluginLoader.installPlugin(absolutePluginApkPath);即可安装一个插件


什么是插件文件描述文件？
        插件文件描述文件是对插件apk的描述，格式为json格式的文本文件。用来指明当前插件提供了哪些fragment和activity可以供宿主程   序使用。在安装插件的过程当中，插件安装器会去读取这个文件，并将文件中列出的fragment和activity注册到插件列表当中。当要显示某个插件的时候，再从这个列表中查找插件。
