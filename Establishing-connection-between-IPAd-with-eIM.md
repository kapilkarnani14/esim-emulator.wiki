To establish secure between IPAd with eIM as required in standard, we are going to implement Secure Connection using HTTP over TCP. 

## Dependencies 

OpenSSL
crypto

### Please install Dependencies using 
* sudo apt install openssl libssl-dev

### To compile the IPAd.c which acts as a server file, please execute 
* gcc -o IPAd IPAd.c -lssl -lcrypto

### To compile eIM please execute 
* gcc -o eIM eIM.c -lssl -lcrypto




