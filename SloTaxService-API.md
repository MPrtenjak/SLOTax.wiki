##This page will explain SloTaxService API 

The API is clear and simple.

The use case can be seen in test project **SloTaxGuiTest** which is simple XAML application _without any fancy programing concepts so it is really clean and easy to follow._

##Quick preview

The main class in the library is `TaxService` class which is responsible for communication with government servers.

To initiate `TaxService` class you have to prepare a `Settings` object which holds the settings for communications and digital certificates. To help you manage digital certificates you can use `Certificate` helper class. The return value from government servers is unpacked in `ReturnValue` class.

The rest of the page will guide you from bottom (`Certificate` class) to top (`TaxService` class).

###Certificate class

This is a small helper class which will return you the list of digital certificates on current computer or file system.

You can search digital certificates:
* **by Serial number** (`GetBySerialNumber`), 
* **by Tax number** (`GetBytaxNumber`) or 
* list **all digital keys issued by FURS** (`GetAllFursCertificates`), which is a government agency responsible for taxes.

###Settings class

Once you have got digital certificate, you can initiate `Settings` class. Constructor expect 3 elements:
* digital certificate,
* fursWebServiceURL (constant)
* fursXmlNamespace (constant)

As you can see, two of the arguments are constants, so you can initiate `Settings` class by passing only the digital certificate. With that in mind there are two helper methods:
* `CreateTestSettings` (which will create settings for test environment)
* `CreateProductionSettings` (which will create settings for production environment)

Test and production environment are meant as environments on government servers so anything you send to test server (test environment) is discarded, but anything you send to production servers will be stored and billed to you as taxes :)! _Of course there is also a safety net because to access production servers you need a production digital certificate!_

###TaxServer class

As soon as you create a Setting class you can initiate TaxServer class and start sending messages to FURS.

You can send 3 types of messages to FURS:
* Echo mesage (`SendEcho`), which is a kind of test to see if everything works Ok
* **Business Premise** message (`SendBusinessPremise`) which is required before you can send Invoices. You are required to send this message whenever you change the location the store
* **Invoice** message (`SendInvoice`) which is kind of main function because you will mostly use this one as you are required to send any Invoice you issue to customers
* You can also use generic `Send` message which will determine the message type by its XML structure






