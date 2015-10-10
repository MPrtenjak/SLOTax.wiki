##This page will explain SloTaxService API 

The API is clear and simple.

The use case can be seen in test project **SloTaxGuiTest** which is simple XAML application _without any fancy programing concepts so it is really clean and easy to follow._

##Quick preview

The main class in the library is `TaxService` class which is responsible for communication with government servers.

To initiate `TaxService` class you have to prepare a `Settings` object which holds the settings for communications and digital certificates. To help you manage digital certificates you can use `Certificate` helper class. The return value from government servers is unpacked in `ReturnValue` class.

The rest of the page will guide you from bottom (`Certificate` class) to top (`TaxService` class).

###Certificate

This is a small helper class which will return you the list of digital certificates on current computer or file system.

You can search digital certificates:
* **by Serial number** (`GetBySerialNumber`), 
* **by Tax number** (`GetBytaxNumber`) or 
* list **all digital keys issued by FURS** (`GetAllFursCertificates`), which is a government agency responsible for taxes.

###Settings

Once you have got digital certificate, you can initiate `Settings` class. Constructor expect 3 elements:
* digital certificate,
* fursWebServiceURL (constant)
* fursXmlNamespace (constant)

As you can see, two of the arguments are constants, so you can initiate `Settings` class by passing only the digital certificate. With that in mind there are two helper methods:
* `CreateTestSettings` (which will create settings for test environment)
* `CreateProductionSettings` (which will create settings for production environment)

