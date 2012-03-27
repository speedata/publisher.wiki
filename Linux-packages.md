The following instructions are valid for **Ubuntu 11.10**. Please tell me if the packages work on other versions as well.

Add the following file to `/etc/apt/sources.list.d/speedata.list`:

    deb http://software.speedata.de/download/public stable main

Update your package list: 

     sudo apt-get update

and install the speedata Publisher:

    sudo apt-get install speedata-publisher

You will get complaints about an unknown key. If you want to make sure that the software comes from us, just add our GPG key:

    curl -O http://de.speedata.s3.amazonaws.com/gpgkey-speedata.txt
    sudo apt-key add gpgkey-speedata.txt

After you have installed the speedata publisher, you should be able to run `sprun` and access the HTML documentation in `/usr/share/doc/speedata-publisher/`