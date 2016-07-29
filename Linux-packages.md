The following instructions are valid for **Ubuntu 16.04** and earlier. They might work for similar systems as well. Reports are welcome.

Add the following file to `/etc/apt/sources.list.d/speedata.list`:

    deb https://software.speedata.de/download/devel stable main

(or `deb https://software.speedata.de/download/public stable main` for stable releases, but `.../devel` is recommended).

Update your package list: 

     sudo apt-get update

and install the speedata Publisher:

    sudo apt-get install speedata-publisher

You will get complaints about an unknown key. If you want to make sure that the software comes from us, just add our GPG key:

    curl -O http://de.speedata.s3.amazonaws.com/gpgkey-speedata.txt
    sudo apt-key add gpgkey-speedata.txt

After you have installed the speedata publisher, you should be able to run `sp doc` and access the HTML documentation in `/usr/share/doc/speedata-publisher/`
