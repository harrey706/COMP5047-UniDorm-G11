**Quality requirements**

the main purpose of this section of the coursework is mainly to identify and scrutinise quality requirements for the Warden system I will be making focusing on the offline inspection capability.
this feature allows warden staff to execute inspection in places where Internet connection or stability deems to be poor or non existent.
Therefore the warden must be able to save files and documents when connnection on not available and. one the connection returns they should be able to synchronise automatically without manual check with the system.

**Security and Privacy**

The inspection records might contain sensible information about the buildings of the university such as maintenance problems and safety issues therefore the system must be able to protect these informations from unauthorised access. 
These are the security measures that the warden app must include to protect personal information.
The data for the inspection must be encrypted when stored on a device locally on a device in which helps protect information in case a device has been reported lost or stolen
the wardens must log in before being able to access inspection records as it ensures that only authorised users are able to use the system.
the data of the system must be encrypted when the synchronisation with the server is being executed, this is for preventing unauthorised access
The warden should not be able to access buildings and records in which they do not have authorisation or permission to view
The warden system should be able to record key actions such as creating or updating inspection or even synchronisation of inspections, by doing this can greatly magnify suspicious activity identification 

**App performance**

The system in within this app should be able to quickly respond in a way that wardens can complete inspections without the need of unnecessary delays which is crucial when working in areas with little or no internet access. 
For this reason I have made a list of requirements in which my application should follow:
All the texts as well as the checklist must be able to be saved locally when the warden submits the file
Before saving locally, the system must be able to check that the device in which the data has been saved upon has enough storage
The process of synchronisation should start in within 5 seconds after there is a clear and stable internet connection
The system should have an UI in which clearly displays the the inspection has been saved and also when synchronisation is executing
Lastly, in order for the wardens to work at full efficiency, the synchronisation should happens in the background as it should not disturb the wardens.

**App Reliability**

When the connection is unstable, I expect the app to work correctly as the wardens should not lost the information of their inspection if the connection ceases to work.
by doing so the system must allow wardens to save all the details of the inspection even without internet connection
The device should retain the inspection data if the application crashes as well as if the internet isn't available
If a warden uploads a file and for some reason the file fails to upload, then the system must automatically retry synchronisation without any human interaction.
If a warden happens to upload the same inspection twice then the system must prevent it by identifying if the exact same inspection has been uploaded once
If a warden happens to forget to synchronise, the application should identify inspection in which have not yet synchronised and ping the wardens about it 
Lastly, if multiple wardens happen to change an inspection or if the same. inspection has been changed on different devices, the system should display the conflict in a log and possibly ping the wardens about the matter 

**App scalability** 

As the institute grows, the application must be able to handle a higher number of users and inspection records in order to hold more incoming students. furthermore the application should also continue to work when wardens synchronise their inspection contemporaneously 
The system should be able to support various wardens uploading inspection record at the same time as well as allowing additional university buildings and halls to be added without reworking the system 
The capacity of the storage should exponentially increase as more inspection photos and records are collected.

**References**

Information Commissioner's Office (ICO) (n.d.) A guide to data security. Available at: https://ico.org.uk/for-organisations/uk-GDPR-guidance-and-resources/security/a-guide-to-data-security/
OWASP (2023) OWASP API Security Top 10 – 2023. Available at: https://api-security.owasp.org/editions/2023/en/0x00-header/
