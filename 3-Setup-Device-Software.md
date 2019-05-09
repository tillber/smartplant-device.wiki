### Setup Device Software
[IBM Device Documentation](https://cloud.ibm.com/docs/services/IoT?topic=iot-platform-getting-started)

* Download or clone the repository.

* Open app.js with your text editor and edit the variables ORG_ID and ACCESS_TOKEN according to your own device credentials in the previous section.

![app.js](https://i.imgur.com/QnCcOVt.png)

* Open device.js with your text editor and edit the domain, type and id  inside device_config according to your own device credentials.


![device.js](https://i.imgur.com/MUufuHa.png)

* Start your system terminal in same folder where the repository is located and type  `npm install`. This installs all the required node dependencies for the device such as ibmiotf.

* In the system terminal, navigate to the same folder where the file app.js is, type `node app.js`

Your device should be up and running. To check if the device is generating data, log back in to your IBM Cloud account and navigate to your device. Under the tab “Recent Events”, there should be information on the data your device is generating out. 

### Potential Problems
`“Cannot find module ‘/..’”`: Happens after running node app.js. Remove the folder node_modules and reinstall modules with first command `npm install`.

The free version of IBM Cloud limits the amount of data to be uploaded from the device. You will no longer be able to send data up to the cloud once the limit has been reached. The limit resets each month.