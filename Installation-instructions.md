# How to install the speedata Publisher on your system

If you use Ubuntu 12.04 (or a similar system), you can try out [[the deb-file we have prepared|Linux Packages]].

Otherwise: go to [our download page](http://download.speedata.de/public/publisher/ ) and download the latest package for your operating system. If you can't find a suitable package, drop us a note ([[see the contact page|contact]]). You can unzip the file anywhere in the filesystem you want. You don't need root/administrator rights to use the publisher.

The next step is optional: add the `bin` subdirectory to the PATH environment variable.

## Add `bin` directory to the PATH environment variable

### Non-permanent: use the terminal to change to the `bin` directory of unzipped file:

On Linux / Mac OS X:

    $ cd speedata-publisher-linux-amd64-1.5.14-7b088d1/bin
    $ export PATH=$PATH:$PWD

(the `$` is the command prompt)

On Windows systems:

    C:\>cd speedata-publisher-windows-i386-1.5.14-7b088d1\bin
    C:\>set PATH=%PATH%;%CD%

(where `C:\>` is the command prompt)

The name of the directory will be different on your system.

### Permanent

On Linux

Edit the startup file for your system. This depends heavily on your shell/distribution. Usually it is something like `.bashrc` or `.bash_profile` in your home  directory or `/etc/profile` for a system wide installation. Add a line like this:

    export PATH=$PATH:/path/to/your/installation

On Mac OS X:

Add a file in `/etc/paths.d` with one line (the path do the bin directory):

    $ cd speedata-publisher-linux-amd64-1.5.14-7b088d1/bin
    $ echo $PWD | sudo tee /etc/paths.d/speedata

For a local installation see Linux

On Windows:

See http://www.computerhope.com/issues/ch000549.htm for instructions.
