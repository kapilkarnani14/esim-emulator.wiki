Welcome to the esim-emulator wiki!

To run this emulator please install dependencies and then use make to compile it. 

This documentation is divided into several sections
* Installing Dependencies
* Profile Downloading 
* Profile Enabling
* list goes on

## Installing Dependencies 
OpenSSL
crypto

### Please install Dependencies using 
* sudo apt install openssl libssl-dev


## Profile Downloading 
### Procedure for IPA initiated profile download: 
1. IPA establish secure connection with eIM
2. eIM package retrieval 
3. IPA parses eIM package to retrieve AC (Activation Code)
 * Contains information about SM-DP+ address and other relevant information needed for profile downloading

Please compile the emulator using 
* make 
* ./emulator
choose Profile Download option (1) and wait for emulator to work

Reference 
Profile download procedure is described in detailed in Section 3.2: Profile Download and Installation, of eSIM IoT Technical Specification 
