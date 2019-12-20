## Please run the Windows Form App with the platform as x86

As part of POC - The Sale Deed Registry Desktop App is designed to persist the property asset information on Sqlite. Hence the dependency with the Sqlite - SQLitePlatformWin32

The future will be utilizing the true Blockchain DB like Bigchain DB.

![alt text](
https://raw.githubusercontent.com/ranjancse26/Stratis-SaleDeedRegistry/master/SaleDeedRegistry-Images/WinForm/Compile-x86.png "Compile with x86")

### Here are the instructions for testing the Sale Deed Registry Console App

1) Please create three unique address for Buyer, Seller/Owner and Payee. We'll be using the Payee Address as a Contract Parameter.

![alt text](https://raw.githubusercontent.com/ranjancse26/Stratis-SaleDeedRegistry/master/SaleDeedRegistry-Images/CreateUniqueAddresses.png "Create Unique Addresses")

2) Open Cirrus Core and create a new Contract and specify the Payee Address as a parameter. Also make a note on the Sender Address.

![alt text](https://raw.githubusercontent.com/ranjancse26/Stratis-SaleDeedRegistry/master/SaleDeedRegistry-Images/CreatingSmartContract_1.png "Contract Creation")

3) On the Smart Contracts Tab, Click to see the Receipt Info. Please make a note of the Contract Address.

![alt text](https://raw.githubusercontent.com/ranjancse26/Stratis-SaleDeedRegistry/master/SaleDeedRegistry-Images/ContractCreation-ReceiptInfo.png "Contract Receipt Info")

4) Open the Windows Form App - SaleDeedRegistry.Desktop -> app.config and then replace the Sender, Payee and Contract Address. **Please make sure to keep the Buyer and Owner Address as blank.**

```
<add key="BuyerAddress" value="" />
<add key="OwnerAddress" value="" />
<add key="SenderAddress" value="CUtNvY1Jxpn4V4RD1tgphsUKpQdo4q5i54" />
<add key="PayeeAddress" value="CUtNvY1Jxpn4V4RD1tgphsUKpQdo4q5i54" />
<add key="ContractAddress" value="CLsDoVPG2zbDWCYvQmdaj5DBcg7BiRu1mV" />
```

5) Run the SaleDeedRegistry.Desktop App
7) Create your own Signature by choosing the Signature Pad option. You need that while creating the person info. Please make sure to create two signature. One for the property owner and the other for Sale Deed Registry handling supervisor.
6) Create the person info. We need that for creating the property asset. Please specify the Wallet Address with the Seller/Owner address as noted in the first step. For Aaddhar and PAN Number, you may use the below samples ones.

Aaddhar - 499118665246, PAN Number - AAAPL1234C

![alt text](https://raw.githubusercontent.com/ranjancse26/Stratis-SaleDeedRegistry/master/SaleDeedRegistry-Images/WinForm/CreateOrUpdatePerson.png "Create Person Info")

8) Create an Asset Info as shown below

![alt text](https://raw.githubusercontent.com/ranjancse26/Stratis-SaleDeedRegistry/master/SaleDeedRegistry-Images/WinForm/CreateAsset.png "Create Asset")

9) Make sure to copy the Asset Id.
10) Click on the Sale Deed Menu item and then copy paste the Asset Id and key in the Buyer and Seller Address as noted in the above steps.

![alt text](https://raw.githubusercontent.com/ranjancse26/Stratis-SaleDeedRegistry/master/SaleDeedRegistry-Images/WinForm/SaleDeedRegistry.png "Sale Deed Registry")

11) Click on Get State, It should show up and NotStarted say if you are performing the Sale Deed Registry for the first time. Which means you have never performed one for that Asset Id.

12) Try performing the Sale Deed Registry Transaction by click on the buttons started 1 to 5 and see the transaction responses too.
