Loosely based upon the instructions found [here](http://asysadmin.tumblr.com/post/32941224574/running-nginx-on-windows-as-a-service).  I crafted the following and it provided me with a fully working sinopia service installation:

1. Create a directory for sinopia 
    * `mkdir c:\sinopia`
    * `cd c:\sinopia`
2. Install sinopia locally (I ran into npm issues with global installs)
    * `npm install sinopia`
3. Create your config.yaml file in this location (`c:\sinopia\config.yaml`)
4. Windows Service Setup
    * ## Using NSSM:
        _ALTERNATIVE METHOD_:  (WinSW package was missing when I tried to download it)
        * Download [NSSM](https://www.nssm.cc/download/) and extract
        * Open an administrative command
        * Browse to the nssm extract location
        * Run `nssm install sinopia`
          At a minimum you must fill in the _Application_ tab Path, Startup directory and Arguments fields.
          Assuming an install with node in the system path and a location of c:\sinopia the below values will work:
            * Path: `node`
            * Startup directory: `c:\sinopia`
            * Arguments: `c:\sinopia\node_modules\sinopia\lib\cli.js -c c:\sinopia\config.yaml`

          You can adjust other service settings under other tabs as desired.
          When you are done, click _Install service_ button
        * Start the service `sc start sinopia`

    * ## Using WinSW
        * As of 2015-10-27, WinSW is no longer available at the below location.  Please follow the Using NSSM instructions above.
        * Download [WinSW](http://download.java.net/maven/2/com/sun/winsw/winsw/)
            * Place the executable (e.g. `winsw-1.9-bin.exe`) into this folder (`c:\sinopia`) and rename it to `sinopia-winsw.exe`
        * Create a configuration file in `c:\sinopia`, named `sinopia-winsw.xml` with the following configuration
`xml
<service>
  <id>sinopia</id>
  <name>sinopia</name>
  <description>sinopia</description>
  <executable>node</executable>
  <arguments>c:\sinopia\node_modules\sinopia\lib\cli.js -c c:\sinopia\config.yaml</arguments>
  <logmode>roll</logmode>
  <workingdirectory>c:\sinopia\</workingdirectory>
</service>
`

        * Install your service
            * `cd c:\sinopia`
            * `sinopia-winsw.exe install`
        * Start your service
            * `sinopia-winsw.exe start`
Some of the above config is more verbose than I had expected, it appears as though 'workingdirectory' is ignored, but other than that, this works for me and allows my sinopia instance to persist between restarts of the server, and also restart itself should there be any crashes of the sinopia process.
