# Install the extension

## Deploy Atlas

Once the nupkg extracted you should see the following files / folders : 
*  licenses/ containing the information on the licence of this project 
*  ReadMe.md this documentation as a ReadMe file
*  **Atlas_2.2.0.exe** the installer of Atlas

Launch **Atlas_2.2.0.exe** and choose in which folder you want to deploy the platform.
Once the extraction done, open that folder 

### ⚠️ If Node.js v14 or above is not installed on the machine
Launch the **node-v14.16.1-x64.msi** and install Node js on your machine.

### Deploy Atlas as a Windows service
To install and configure Atlas, launch **install.bat** in **Administrator mode**. This batch will fetch and deploy the latest libraries used by Atlas.
Once the installation is done, Atlas should run as a service on your instance.

### Deploy the extensions 
💡 If you try to replace an existing plugin file, you'll have to stop the instance first.

:warning: Don't forget to allow this extension in your Neo4j configuration file. 
In you **neo4j.conf** file ( most of the time in %PROGRAM DATA%/Cast/ImagingSystem/neo4j ) 
Edit the line to allow the custom extensions to run  :
Change `dbms.security.procedures.unrestricted=apoc.*`
to `dbms.security.procedures.unrestricted=apoc.*, *`
For more information, please refer to the official documentation.


Go to the extensions/ folder in the Atlas directory. Are now displayed 3 subfolders:
* ArtemisWorkspace containing **artemis-extension-X.X.X.jar**_ with X.X.X the name of the current version_
* DemeterWorkspace containing **demeter-extension-X.X.X.jar** _ with X.X.X the name of the current version_
* Paris containing ** Paris-X.X.X.jar**  _ with X.X.X the name of the current version_