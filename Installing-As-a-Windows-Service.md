Based upon instructions found at: http://asysadmin.tumblr.com/post/32941224574/running-nginx-on-windows-as-a-service

These instructions gave me a fully working sinopia service installation:

* Create a directory for sinopia 
** mkdir c:\sinopia
** cd c:\sinopia
* Install sinopia locally (I ran into npm issues with global installs)
** npm install sinopia
* Download [WinSW](http://download.java.net/maven/2/com/sun/winsw/winsw/)
** Create your config.yaml file in this location (c:\sinopia\config.yaml)
** Place the executable (e.g. winsw-1.9-bin.exe) into this folder (c:\sinopia) and name it 'sinopia-winsw.exe'
* Create a configuration file in c:\sinopia, named 'sinopia-winsw.xml' with the following configuration
<service>
  <id>sinopia</id>
  <name>sinopia</name>
  <description>sinopia</description>
  <executable>node</executable>
  <arguments>c:\sinopia\node_modules\sinopia\lib\cli.js -c c:\sinopia\config.yaml</arguments>
  <logmode>roll</logmode>
  <workingdirectory>c:\sinopia\</workingdirectory>
</service>
* Install your service
** cd c:\sinopia
** sinopia-winsw.exe install

Now all that is needed is to start the service (this can be done through the sinopia-winsw.exe start command or through the task manager as normal)

Some of the above config is more verbose than I had expected, it appears as though 'workingdirectory' is ignored, but other than that, this works for me and allows my sinopia instance to persist between restarts of the server, and also restart itself should there be any crashes of the sinopia process.