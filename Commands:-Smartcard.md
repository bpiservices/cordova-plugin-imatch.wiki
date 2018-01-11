### Smartcardreader
The iMatch device contains the NXP AN10207 Smartcardreader.

### Commands
* device: `scr` method: `power_on` params: empty
* device: `scr` method: `power_off` params: empty
* device: `nfc` method: `c_apdu` params: base64 encoded APDU command. Response: base64 encoded APDU response. 

### Usage
To work with ISO7816 based cards you need to construct and handle application protocol data unit ([APDU](https://en.wikipedia.org/wiki/Smart_card_application_protocol_data_unit)). See [this site](http://cardwerk.com/smart-card-standard-iso7816-4-section-6-basic-interindustry-commands/) for a list of basic commands.
