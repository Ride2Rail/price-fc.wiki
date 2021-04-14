# Code: [exchange_rates.py](https://github.com/Ride2Rail/price-fc/blob/main/exchangeratesAPI/exchange_rates.py)

# Description 

Python script ***"exchange_rates.py"*** implements class called ***exchange_rates*** maintaining information about the exchange rates that are used to convert prices to EUR. The latest information about the exchange rates is downloaded from the service provided by the European Central Bank (ECB) available on the link [https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml](https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml). 

Example of the XML file:

```xml
<gesmes:Envelope xmlns:gesmes="http://www.gesmes.org/xml/2002-08-01" xmlns="http://www.ecb.int/vocabulary/2002-08-01/eurofxref">
<gesmes:subject>Reference rates</gesmes:subject>
<gesmes:Sender>
<gesmes:name>European Central Bank</gesmes:name>
</gesmes:Sender>
<Cube>
<Cube time="2021-04-13">
<Cube currency="USD" rate="1.1896"/>
<Cube currency="JPY" rate="130.23"/>
<Cube currency="BGN" rate="1.9558"/>
<Cube currency="CZK" rate="26.016"/>
<Cube currency="DKK" rate="7.4374"/>
<Cube currency="GBP" rate="0.86698"/>
<Cube currency="HUF" rate="359.44"/>
<Cube currency="PLN" rate="4.5668"/>
<Cube currency="RON" rate="4.9223"/>
<Cube currency="SEK" rate="10.2110"/>
<Cube currency="CHF" rate="1.1001"/>
<Cube currency="ISK" rate="151.90"/>
<Cube currency="NOK" rate="10.1675"/>
<Cube currency="HRK" rate="7.5695"/>
<Cube currency="RUB" rate="91.8450"/>
<Cube currency="TRY" rate="9.6893"/>
<Cube currency="AUD" rate="1.5652"/>
<Cube currency="BRL" rate="6.8216"/>
<Cube currency="CAD" rate="1.5006"/>
<Cube currency="CNY" rate="7.7905"/>
<Cube currency="HKD" rate="9.2477"/>
<Cube currency="IDR" rate="17431.21"/>
<Cube currency="ILS" rate="3.9300"/>
<Cube currency="INR" rate="89.7215"/>
<Cube currency="KRW" rate="1337.32"/>
<Cube currency="MXN" rate="24.0251"/>
<Cube currency="MYR" rate="4.9190"/>
<Cube currency="NZD" rate="1.6946"/>
<Cube currency="PHP" rate="57.854"/>
<Cube currency="SGD" rate="1.5981"/>
<Cube currency="THB" rate="37.579"/>
<Cube currency="ZAR" rate="17.4228"/>
</Cube>
</Cube>
</gesmes:Envelope>
``` 

## Class Attributes

```Python
    # dictionary of exchange rates
    rates = {}
    # datetime when the dictionary was created/updated
    date  = None
``` 

## Class Methods
```Python
def __init__(self):
``` 
Constructor reading exchange rates from the ECB service and compiling dictionary of exchange rates.

```Python
def read_data(self):
``` 
Method reading exchange rates from the ECB srvice and compiling a dictionary of exchange rates. The current date-time when the update of exchange rates is done is recorded. If the reading of exchange rates from the ECB service fails a warning message is logged.

```Python
def is_currency_supported(self, currency):
``` 
Method returning True if provided currency is supported and False otherwise.

```Python
def get_rate(self, currency):
``` 
Method returning exchange rate for a currency that is given as an argument. The date-time of the last update of exchange rates is compared with the current date-time and if they are different exchange rates are first updated.

```Python
def print(self):
``` 
Method printing the dictionary with exchange rates on the screen.


