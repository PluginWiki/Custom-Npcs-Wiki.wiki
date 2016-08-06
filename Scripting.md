**Scripting 1.7.x, 1.8.0**
**编写1.7.x, 1.8.0脚本**

> Starting 1.8.8 scripting changed because I hooked it into the modding api.

1.8.8开始, 脚本编写发生了变化. 因为我用钩子把它拉进了api里

[老版本JavaDoc](http://www.kodevelopment.nl/customnpcs/oldapi)

[**Javadoc**](http://www.kodevelopment.nl/customnpcs/api)

## Languages
## 编写语言
> By default java only supports javascript if you are on the latest version, but its possible to install other scripting languages by downloading their libraries and putting them in the mods folder. For example:

最新版Java默认只支持JavaScript. 但是一样可以加载其他的脚本语言通过下载他们的库并让Forge将其加载(Bukkit同理). 例如:

>     ECMAScript(more commenly know as javascript): Should be available if you are on the latest java version. (If you have java 8 and it’s not available, go to your java/jre/lib/ext folder and copy the nashorn.jar to the mods folder)
>     Python: Download the standalone jar from the Jython website and put it in the mods folder.
>     Lua: Download the luaj.zip from the Luaj website and put the lib/luaj-jse.jar into the mods folder. lua script example
>     Ruby: Download the jruby.zip from the JRuby website and put the lib/jruby.jar into the mods folder.
>     Php: Download the JavaBridge and php-script.jar from the php-java-bridge website and put them in the mods folder

* ECMAScript(一般叫做JavaScript): 最新版本的Java已经默认可用. 如果你安装了Jre1.8依旧不可用, 去"java/jre/lib/ext"目录复制"nashorn.jar"文件到你的"mods"文件夹
* Python: 从Jython官网下载库文件并将其放入"mods"文件夹.
* Lua: 从Luaj官网下载luaj.zip然后把压缩包里的"lib/luaj-jse.jar"放进"mods"文件夹.
* Ruby: 从JRuby下载jruby.zip然后把压缩包里的"lib/jruby.jar"放进"mods"文件夹
* Php: 从java-bridge官网下载JavaBridge和php-script.jar然后把它们丢进"mods"文件夹


**就不能放入官方库里吗= =**