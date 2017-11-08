# **Google API Batch Geocoder User Guide 2017**

## 1: Install required Python packages on your computer  

You will need to install the following packages to use the geocoder: googlemaps, requests, and logging. It's easy to install packages using the package management system known as pip. If you have Python 2.7.9 or later, you should already have pip installed. You will not need administrator access to install Python packages. Open up the Windows Command Line and type pip install package name – congratulations you now have your requested package installed in your Python library!

Note: if you receive this message: 'pip' is not recognized as an internal or external command, operable program or batch file, your computer doesn’t know where to find the python interpreter. You can either update your system PATH variable (instructions: https://docs.python.org/2/faq/windows.html) or you can simply navigate to the directory where pip.exe is installed (usually C:\Python27\Scripts) and then type the pip command.

## 2: Get a Google Maps Geocoding API key
If you don’t already have a Google Account, you will need to sign up for one. If you don’t want a Google Account, you may still use the geocoder, but will be limited to a rate of one address per second (using an API key will get you 50 addresses per second). While signed into your Google Account, go to https://developers.google.com  

    1. Click on See the full product directory  Product Index  Google Maps Geocoding API  

    2. In the menu on the left hand side of the screen, click Get API Key  

    3. Click the Get a Key button  

    4. With Create a New Project selected, Click Continue  

    5. Select a name for your new project and click CREATE AND ENABLE API. A window with your API key will display. It will look like a long sequence of letters and numbers. Copy the key and click DONE or select API Console if you would like to restrict requests to specific IP addresses. This is an added layer of security for your key. If you key gets stolen, requests from unspecified IP addresses will be denied.  

    6. You can log back into the Google Developers Console at any time to view your projects, keys, and usage data.  

## 3: Prepare your data for geocoding
There are three requirements you need to meet in order to successfully geocode your data: 1) your dataset needs to be saved as a comma separated file (.csv), 2) your address information should be stored in a single variable (i.e. Address should contain street, city, state, and zip), and 3) your file name and variable names cannot contain blank spaces.

## 4: Geocode your data
Run the Batch_geocoder_GoogleAPI_2017_Update.py program. When geocoding is complete, your output file will contain your original dataset plus the following fields:  
* accuracy – this tells you whether Google was able to find an exact location, or interpolated the location based on the street address value  

* google_place_id – this is an additional parameter that might help you find a more accurate latitude and longitude value if geocoding was not successful, or did not meet your acceptable accuracy standards. You can also use this value to access information about the location if it is a place of business (hours, phone number, etc.)  

* latitude  

* longitude  

* number_of_results – sometimes Google finds more than one location that matches your address/description, however the Batch_geocoder_GoogleAPI_2017_Update.py will only output the first result. If you see a number greater than 1 here, it's a good idea to verify your result  

* status – will display 'OK' if your address was successfully geocoded. For other status codes, refer to the Google Developer Guide.  

* Type - indicates the address type. Most commonly, you will see street_address or premise. For other values, consult the Google Developer Guide.  


