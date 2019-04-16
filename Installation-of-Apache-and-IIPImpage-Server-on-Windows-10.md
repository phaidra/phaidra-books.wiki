Back to [[Home]].

***

This instruction is based on the documentation [How-to install IIPImageServer on your Windows computer using Apache 2.2 in 11 easy steps!](http://iipimage.sourceforge.net/2008/06/how-to-install-iipimageserver-on-your-windows-computer-using-apache-22-in-11-easy-steps/). As this documentation was created in 2008 the comments and readme files included in the zip files of the installation packages have to be considered. 

# Installation of Apache

For the installation the 32 bit version of Apache 2.4.37 was downloaded from [Apache Lounge](https://www.apachelounge.com/download/). The 32 bit version has been chosen because the IIPImage server installation was only available in 32 bit.

* Download `httpd-2.4.37-win32-VC15.zip` and extract the content to the directory `C:\Apache24`
* As a different server installation (IIS) already uses the port 80, the file `conf\httpd.conf` had to be modified to change the port for the Apache installation. In this case in line 60 the attribute Listen has been set to 9090:
    `Listen 9090`

To start the server perform the following steps: 

* Open the command line window and change the directory to `C:\Apache24\bin`. Finally execute `httpd.exe`
* Open the url `http://localhost:9090` in your browser. 

The browser should show now a page saying "It works!". (The package "Visual C++ Redistributable for Visual Studio 2017 x86" was already installed on my Windows 10 computer. The readme file of the Apache server mentions it as a prerequisite.)

# Installation of mod_fcgid

For the installation the file `mod_fcgid-2.3.9-win32-VC15.zip` has been downloaded from [Apache Lounge](https://www.apachelounge.com/download/).

* Extract `mod_fcgid-2.3.9-win32-VC15.zip`.
* Copy the file `mod_fcgid.so` into the directory `C:\Apache24\modules`.
* Add the following lines at the end of the file `conf/httpd.conf`:

    `#mod_fcgid`

    `LoadModule fcgid_module modules/mod_fcgid.so`
* Restart your Apache server. 

# Installation of IIPImage Server

Download the file `iipsrv-1.0-win32.zip` from the [download page of the IIPImage server](http://iipimage.sourceforge.net/download/).

* Extract `iipsrv-1.0-win32.zip`
* Copy the extracted directory `fcgi-bin` into the folder `C:\Apache24`
* In the directory `C:\Apache24\conf\extra` the file `httpd-iipimage.conf` has to be created and the following content has to be saved in it: 
```
            # Settings for user home directories
            #
            # Required module: mod_fcgid
            # Create a directory for the iipsrv binary
            ScriptAlias /fcgi-bin/ "C:/Apache24/fcgi-bin/"
            # Set the options on that directory
            <directory "C:/Apache24/fcgi-bin">
            Header set Access-Control-Allow-Origin "*"
              AllowOverride None
              Options None
              Require all granted
              # Set the module handler
              AddHandler fcgid-script .fcgi
            </directory>
            # Set our environment variables for the IIP server
            #Logging is OFF
            #DefaultInitEnv VERBOSITY "0"
            #full logging
            #DefaultInitEnv VERBOSITY "10"
            #DefaultInitEnv LOGFILE "C:/Apache24/logs/IIPImageServer.log"
            #DefaultInitEnv MAX_IMAGE_CACHE_SIZE "10"
            #DefaultInitEnv JPEG_QUALITY "50"
            #DefaultInitEnv MAX_CVT "3000"
            #DefaultInitEnv FILESYSTEM_PREFIX "c:/Apache24/img/"

            FcgidInitialEnv VERBOSITY "10"
            FcgidInitialEnv LOGFILE "C:/Apache24/logs/IIPImageServer.log"
            FcgidInitialEnv MAX_IMAGE_CACHE_SIZE "10"
            FcgidInitialEnv JPEG_QUALITY "50"
            FcgidInitialEnv MAX_CVT "3000"
            FcgidInitialEnv FILESYSTEM_PREFIX "c:/Apache24/img/"


            # Define the idle timeout as unlimited and the number of processes we want
            #IdleTimeout -1


            # Define the idle timeout as unlimited and the number of
            # processes we want
            FcgidIdleTimeout 0
            FcgidMaxProcessesPerClass 1
```

* In the file `conf\httpd.conf` underneath the line
`<Directory "${SRVROOT}/htdocs">`
the following line needs to be added:
`Header set Access-Control-Allow-Origin "*"`
This is for the case that `manifest.json` files are hosted in the `htdocs` directory of your Apache server. Otherwise a Cross origin request might get blocked and the Universalviewer cannot show any content. 

* At the end of the file `conf\httpd.conf` the following lines need to be added: 
```
   <IfModule fcgid_module>
    # IIPImageServer configuration directory
    Include conf/extra/httpd-iipimage.conf
   </IfModule>
```
* Restart the Apache server. 
* Open the url `http://localhost:9090/fcgi-bin/iipsrv.fcgi` in your browser. 

Now a website should be shown, on which the version of the IIPImage server and the link to the project homepage is shown.

Loggings of the IIPImage server are now written into the file `C:\Apache24\logs\IIPImageServer.log`. 

***
Back to [[Home]].
