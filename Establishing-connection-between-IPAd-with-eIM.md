To establish secure between IPAd with eIM as required in standard, we are going to implement Secure Connection using HTTP over TCP. 

## Dependencies 

OpenSSL
crypto


To compile the IPAd.c which acts as a server file, please execute with build options including TLS
* gcc -o server IPAd.c -lssl -lcrypto

To compile eIM please execute 
* gcc -o eIM eIM.c -lssl -lcrypto




