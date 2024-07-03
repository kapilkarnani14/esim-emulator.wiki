Welcome to the esim-emulator wiki!

# Links to standards and helpful documentations 

This project's implementation is based on eSIM IoT Technical Specification Version 1.0 which can be found from [GSMA standard](https://www.gsma.com/solutions-and-impact/technologies/esim/wp-content/uploads/2023/05/SGP.31-v1.1.pdf)

Above document describes in great detail the architecture of such a device, procedures, functions and so on, but we still need profiles to test the working of our emulator. 

Several options are available for this, one straightforward option might be to generate dummy testing profiles ourselves and test emulator on that one, if you are interested in that, please head to this: [COMPRION GmbH](https://www.comprion.com/), they provide software solutions for creating profiles from scratch, if you want some helpful video to do so, you might want to check this video: [How To Create an eSIM Profile From Scratch](https://www.youtube.com/watch?v=Xmedo2qL-Io&ab_channel=COMPRIONGmbH), Good Luck with that!

But above option requires a ton of expertise and one must be exactly familiar with what one needs, so there is a lazy option as well. What's best than already created test profiles? It turns out, there are many already created test profiles, they can be found on this github repository: [Generic-eUICC-Test-Profile-for-Device-Testing-Public](https://github.com/GSMATerminals/Generic-eUICC-Test-Profile-for-Device-Testing-Public/tree/master) 

There is also extensive documentation for each version of test profiles, for more information please head to the PDFs in above repository. 

# Implementation Details 

## Profile Downloading 
1. In this case, profile download trigger from eIM Package is used. 
 * Secure connection is established between IPAd and eIM to obtain eIM Package
 * For delivery of eIM package, the method used is: eIM package Retrieval procedure defined in section 3.1.1.1 executed between IPA and eIM 
2. IPAd parses package received in first step. The IPAd identifies if the eIM package contains a profileDownloadTriggerRequest. 
 * We use option (a), which simplifies that this trigger shall contain activation code.
 * Functionality to support option (b) and option (c) are not implemented! 
3. IPAd parses the Activation Code and finds SM-DP+ Address, Activation Code Token, and optional SM-DP+ OID. If format is invalid, it should stop. 
 * Currently format checking functionality is not implemented!  
4. Common mutual authentication procedure is exempted for sake of brevity
5. Profile is downloaded 