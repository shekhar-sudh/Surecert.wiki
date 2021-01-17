Welcome to the Surecert wiki!
------------------------------------------------------------------------------------------------------------------------------------------------
Automated Installation & Management of SSL Certificates for SAP Webdispatcher & SAP Hostagents
(Note - This project has used Venafi as the CA (certificate authority), with minimal changes the code can be adopted for any other CA as well )
------------------------------------------------------------------------------------------------------------------------------------------------
Webdispatchers - 
Use this option if you want to create a new or renew Venafi CA signed certificate for the webdispatcher

	Validate that the SECUDIR is set on the server for webadm or wd*adm, if not, please set it.
	For Webdispatchers (Run surecert as w**adm user only):
		Option 01 - If you are trying to enroll and enable SSL certificate for webdispatcher for the first time using surecert, as w**adm user run me like this -
		./surecert ENROLL webdisp
		Option 02 - If you are trying to renew the expiring SSL certificate for hostagent which was registered using surecert last time, as w**adm user run me like this -
		./surecert RENEW webdisp
		Other available options to check version, help, usage, info can be called as -
		e.g. - " ./surecert -h "

		Other Options:

		-help - for displaying the tool help page
		-h - for displaying the tool help page
		-version - for displaying the tool version information
		-v - for displaying the tool version information
		-u - for displaying usage information
		-usage - for displaying usage information



Hostagents - 	
Use this option if you want to create a new or renew Venafi CA signed certificate for the Hostagent
	For Hostagent (Run surecert as root user only):
		Option 01 - If you are trying to enroll and enable SSL certificate for hostagent for the first time using surecert, as root user run me like this -
		./surecert ENROLL hostagent
		Option 02 - If you are trying to renew the expiring SSL certificate for hostagent which was registered using surecert last time, as root user run me like this -
		./surecert RENEW hostagent
		Other available options to check version, help, usage, info can be called as -

		e.g. - " ./surecert -h "

		Other Options:

		-help - for displaying the tool help page
		-h - for displaying the tool help page
		-version - for displaying the tool version information
		-v - for displaying the tool version information
		-u - for displaying usage information
		-usage - for displaying usage information