To establish secure between IPAd with eIM as required in standard, we are going to implement Secure Connection using HTTP over TCP. 

## Dependencies 

OpenSSL
libcurl

### On linux,

### Installation guide 
* sudo apt-get install libssl-dev libcurl4-openssl-dev
* Install Mongoose by downloading the library from Mongoose's official website.

Further instructions for Mongoose 
* sudo apt -y update
* sudo apt -y install build-essential make gcc-arm-none-eabi stlink-tools git cmake gcc-riscv64-unknown-elf

Clone the repository and copy mongoose.c and mongoose.h in directories where needed

I have created a directory named externalLibs, and I am storing both .c and .h files for this and other libaries here 

To compile the IPAd.c which acts as a server file, please execute with build options including TLS
* gcc -o IPAd IPAd.c ../../externalLibs/mongoose.c -DMG_TLS=MG_TLS_BUILTIN -lssl -lcrypto
For more information please check build options from mongoose: [mongoose build options](https://mongoose.ws/documentation/#build-options)

To compile eIM please execute 
* gcc -o eIM eIM.c -lcurl



