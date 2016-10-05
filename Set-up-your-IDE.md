# Quick guide on setting up your IDE

## Installing Eclipse and WAS Liberty

### Fast way: Set up Eclipse and local WAS Liberty server

1. Download the bundled [IDE from IBM Box](https://ibm.ent.box.com/files/0/f/11564035509/Software)
2. Extract the contents to your preferred location `<IDE_HOME>`
3. Start Eclipse from `<IDE_HOME>\eclipse\eclipse.exe`
4. Open the view 'Servers'
5. Click the link 'No servers are available. Click this link to create a new server...'
6. Select 'IBM > WebSphere Application Server Liberty' and click 'Next'
7. optional - change the Name of the server.
8. Make sure, 'Choose an existing installation' is selected and click 'Browse...'
9. Select the directory `<IDE_HOME>\liberty`
10. Click 'Next' and check whether 'Liberty server' is 'defaultServer' and the User is 'localAdmin'
11. Click 'Finish'

Details are covered by the `<IDE_HOME>\info.txt` as well

### Do-it-yourself: Starting from scratch

* Prerequisite: You have a proper configured JDK running on your system

1. Follow the download instructions for [IBM Bluemix IDE](https://console.ng.bluemix.net/docs/manageapps/eclipsetools/eclipsetools.html)  
   After installing Eclipse and the IBM Bluemix Tools you can install a WAS Liberty
2. Open the view 'Servers'
3. Click the link 'No servers are available. Click this link to create a new server...'
4. Select 'IBM > WebSphere Application Server Liberty' and click 'Next'
5. optional - change the Name of the server.
6. Make sure, 'Install from an archive or a repository'.
7. Click 'Next' and select your
8. Select 'Download and install a new runtime environment from ibm.com:'
9. Chose the 'WAS Liberty with Java EE 7 Full Platform'
10. Finish the Installation

You will have to provide some more user information once the Server instance is started.
