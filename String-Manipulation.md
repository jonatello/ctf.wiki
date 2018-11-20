tr is a very useful tool when it comes to manipulating and translating anything from standard input to standard output. Strings which have been modified with a cipher (such as Caesar Cipher - http://practicalcryptography.com/ciphers/caesar-cipher/) are a great example.

Here is the man page - https://www.freebsd.org/cgi/man.cgi?query=tr&apropos=0&sektion=0&manpath=CentOS+7.0&arch=default&format=html

For example, consider a string which has been modified with a ROT13 cipher. If each character has been substituted with a character 13 letters after it in the alphabet it could be decoded with something like this:

`tr 'A-Za-z' 'N-ZA-Mn-za-m'`