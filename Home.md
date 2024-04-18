Welcome to the acnh_SeedCart wiki!
***This project and documentation is still a work in progress. Thanks for stopping by!***
1. Purpose:
This is my second android Point of Sale (POS) application integrated with 3rd party solution using AIDL communication to process transactions in semi-integrated environment using the theme of Nintendo's Animal Crossing. This project was used to solidify and demonstrate my understanding of using POSLink SDK with BroadPOS Application to complete payments on a Pax Android Payment terminal.

2. Target Devices: Pax Android Terminals
3. Dependencies: 
* POSLink Library
* BroadPOS Application
4. Animal Crossing Seed Cart POS Requirements
a. This POS app will only support Credit EDC for proof of concept purposes. 
b. Following Transactions are supported with the specified information returned:
* * Sale (or auth, postauth):
•	Prompt Amount on ECR Side
•	Capture Cardholder Signature
•	Display and print Results:
o	Transaction Date/Time
o	Account Number - First 6 Last 4
o	Approved Amount
o	Card Type
o	Transaction Type
o	Host Response Information: Host Message, Host Code, etc
o	Transaction Number
o	Reference Number
o	Entry Mode
o	Cardholder Name
o	EMV Information: TC, TVR, AID, TSI, ATC, App Label, CVM
o	EMV Information (Failed Transaction): AC, AIP, AVN, IAUTHD
        Void: 
•	Prompt for password before starting the void
•	Void transaction number using ECR Ref Number, or anything other than RefNum
•	No Interaction needed on BroadPOS UI
        Refund
•	Customer must select items or amount to refund and the application must transfer the funds to the cardholder
•	
* * Close Batch:
        Display Results: 
•	Batch Number
•	MID
•	TID
•	Transaction Counts
•	Result Code/Result Text
* * Transaction Lookup:
•	Look up Transaction by RefNum
•	Display:
o	Transaction Date/Time
o	Account Number - First 6 Last 4
o	Approved Amount
o	Card Type
o	Transaction Type
o	Host Response Information: Host Message, Host Code, etc
o	Transaction Number
o	Reference Number
o	Entry Mode
o	Cardholder Name


 * Images of App: 
-Menu: 
<img width="212" alt="image" src="https://github.com/IsabelleDiokno/acnh_SeedCart-In-Progress-/assets/35979476/9b25b66e-5e23-4f14-9fe0-964e9e5425fb">
-Sale: 
<img width="215" alt="image" src="https://github.com/IsabelleDiokno/acnh_SeedCart-In-Progress-/assets/35979476/465eb9e4-f013-4d6e-973e-8364ba1d1b48">
-Void:
<img width="215" alt="image" src="https://github.com/IsabelleDiokno/acnh_SeedCart-In-Progress-/assets/35979476/88f78a59-568c-4fce-a840-a421e28a8915">
-Transaction Lookup:
<img width="216" alt="image" src="https://github.com/IsabelleDiokno/acnh_SeedCart-In-Progress-/assets/35979476/09a34043-0d35-4ccd-be21-c7d0a055586f">

-4/18/2024 the following features are supported: Added "Cancel" button function to Sale, Void, Refund, Lookup. Updated and improved UI. 
-1/24/2024 the following features are supported: 
* Idle menu screen displays the following information upon application startup:\
•	SN
•	Model Name
•	App Name
•	App Version 
•	OS Version
•	If in Demo mode, display a warning.
* Toggle to switch on Idle menu allowing the user to choose between online and offline mode. 
* Upon toggling back to online mode, offline transactions will be uploaded to the host. If any transactions fail to upload, report them to the user.
*Following Transactions are supported as well as the specified information is returned. 
* * Sale (or auth, postauth):
•	Prompt Amount on ECR Side
•	Capture Cardholder Signature
•	Display and print Results:
o	Transaction Date/Time
o	Account Number - First 6 Last 4
o	Approved Amount
o	Card Type
o	Transaction Type
o	Host Response Information: Host Message, Host Code, etc
o	Transaction Number
o	Reference Number
o	Entry Mode
o	Cardholder Name
o	EMV Information: TC, TVR, AID, TSI, ATC, App Label, CVM
o	EMV Information (Failed Transaction): AC, AIP, AVN, IAUTHD
        Void: 
•	Prompt for password before starting the void
•	Void transaction number using ECR Ref Number, or anything other than RefNum
•	No Interaction needed on BroadPOS UI
        Refund
•	Customer must select items or amount to refund and the application must transfer the funds to the cardholder
•	
* * Close Batch:
        Display Results: 
•	Batch Number
•	MID
•	TID
•	Transaction Counts
•	Result Code/Result Text
* * Transaction Lookup:
•	Look up Transaction by RefNum
•	Display:
o	Transaction Date/Time
o	Account Number - First 6 Last 4
o	Approved Amount
o	Card Type
o	Transaction Type
o	Host Response Information: Host Message, Host Code, etc
o	Transaction Number
o	Reference Number
o	Entry Mode
o	Cardholder Name

Pending Improvements: 
* Displaying to user Batch Close results, Lookup Results
* Improve application speed 



