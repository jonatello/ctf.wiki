xxd is a very useful tool when it comes to converting data to and from hexadecimal

The man page can be found here - https://www.freebsd.org/cgi/man.cgi?query=xxd&apropos=0&sektion=0&manpath=CentOS+7.0&arch=default&format=html

The "-p" flag can be used for plain hedump output

`xxd -p`

The "-r" flag can be used to revert/convert from hexdump to back to binary

`xxd -r -p`