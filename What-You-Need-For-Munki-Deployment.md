Munki requires very little to get started.  

Munki requires a repository, or a set of folders, on a web server. The repository serves as the central hub for your Munki installation and will house your manifests, catalogs, packages and package info files.  It does not care if you're running Apache, nginx, or even IIS. You will need to know what port the web server is operating on, and the hostname or IP address of the server. 

You will need a base level directory, and then folders for the following items ```manifests```, ```catalogs```, ```pkgs```, ```pkgsinfo```, and ```icons```. The Unix version of creating this is:

    mkdir munki_repo
    mkdir munki_repo/catalogs
    mkdir munki_repo/manifests
    mkdir munki_repo/pkgs
    mkdir munki_repo/pkgsinfo

    chmod -R a+rX munki_repo

These folders need to be readable by the web server (i.e., the client) and editable by your admin user on the server.

Munki also requires that you have clients. Specifically, they'll require you to have Mac clients running 10.6.8 or later. Each client will need to have the Munki tools installed, and then configured to be pointed at your repository.

If you're hosting your repository on a Mac using the built in web service, you will likely benefit from having the Munki tools installed on the server, but it's not required.