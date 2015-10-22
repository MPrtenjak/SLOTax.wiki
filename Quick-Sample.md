This example shows how easy is to send message to FURS:

```C#
      var certificateHelper = new Certificates();
      var certificate = certificateHelper.GetByTaxNumber("10129014");
      var settings = Settings.CreateTestSettings(certificate);
      var ts = TaxService.Create(settings);

      ReturnValue rv = ts.SendEcho("This is echo message");
      MessageBox.Show(rv.Success.ToString());
```