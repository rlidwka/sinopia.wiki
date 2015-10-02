Loosely based upon the instructions found [here](http://asysadmin.tumblr.com/post/32941224574/running-nginx-on-windows-as-a-service).  I crafted the following and it provided me with a fully working sinopia service installation:

* Create a directory for sinopia 
    * ``mkdir c:\sinopia``
    * ``cd c:\sinopia``
* Install sinopia locally (I ran into npm issues with global installs)
    * ``npm install sinopia``
* Create your config.yaml file in this location (``c:\sinopia\config.yaml``)
* Download [WinSW](http://download.java.net/maven/2/com/sun/winsw/winsw/)
    * Place the executable (e.g. ``winsw-1.9-bin.exe``) into this folder (``c:\sinopia``) and rename it to ``sinopia-winsw.exe``
* Create a configuration file in ``c:\sinopia``, named ``sinopia-winsw.xml`` with the following configuration
```xml
<service>
  <id>sinopia</id>
  <name>sinopia</name>
  <description>sinopia</description>
  <executable>node</executable>
  <arguments>c:\sinopia\node_modules\sinopia\lib\cli.js -c c:\sinopia\config.yaml</arguments>
  <logmode>roll</logmode>
  <workingdirectory>c:\sinopia\</workingdirectory>
</service>
```
* Install your service
    * ``cd c:\sinopia``
    * ``sinopia-winsw.exe install``
* Start your service
    * ``sinopia-winsw.exe start``

Some of the above config is more verbose than I had expected, it appears as though 'workingdirectory' is ignored, but other than that, this works for me and allows my sinopia instance to persist between restarts of the server, and also restart itself should there be any crashes of the sinopia process.