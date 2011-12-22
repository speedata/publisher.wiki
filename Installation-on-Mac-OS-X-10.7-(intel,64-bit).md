# Steps to install the publisher on Mac OS X

Clone the project first:

1. `git clone git://github.com/speedata/publisher.git`

Put the required binary into the `bin/` directory. Two choices: either download the binary from this server or build your own. The first choice is taken here:

1. `cd publisher/bin`
1. `curl -L -o sdluatex https://github.com/downloads/speedata/publisher/sdluatex-mac-x86_64`
1. `chmod +x sdluatex`

Run the “Hello world” example:

1. `export PATH=$PATH:$PWD`
1. `cd ../examples/helloworld`
1. `sprun`