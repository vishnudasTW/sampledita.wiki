Fast Response Cache Accelerator

Task
To enable and configure Fast Response Cache Accelerator:
The Fast Response Cache Accelerator can be configured using two different ways as described below.
Method 1: Using httpd.conf file
1.	Open the httpd.conf file.
2.	Set the EnableFRCA directive to ON. 
NOTE: User needs to specify the FRCAXXX directives in the configuration file. 
Method 2: Using Configuration and Administration Forms
1.	Open the HTTP Server home page.
2.	Select Configuration and Administration Forms. 
3.	Click/ Select Fast Response Cache Accelerator.
4.	Click Enable Fast Response Cache Accelerator to turn on the dynamic caching.  
5.	Configure the Fast Response Cache Accelerator
6.	Restart the HTTP Server to apply or enable new settings.
NOTE: To configure the Fast Response Cache Accelerator, use the same function as the directives in the httpd.conf file. For more information, visit the Online Help. 


















Concept 

Fast Response Cache Accelerator (FRCA) improves performance of the HTTP Server when serving text and images by caching files, only when a connection is not secure. FRCA catches files from Transmission Control Protocol/Internet Protocol (TCP/IP) but not from the dynamic and protected pages. 
Files are automatically loaded into the cache. Because of this, you don’t need to list files to go in the cache.
What can't be cached:
•	Dynamically generated content
•	Files containing meta-information
•	Pages generated using Server Side Includes 
•	Objects served from proxy requests
•	Objects served over an SSL connection
•	URLs specified on the FRCANoCaching directive

Once a file is loaded into FRCA, it is accessible and doesn’t require authentication. But you have to configure the HTTP Server to prevent files that require authentication from being loaded into the Cache Accelerator. Use the FRCANoCaching directive to perform this. 




















Reference


What can't be cached using Fast Response Cache Accelerator:
•	Dynamically generated content.
•	Files containing meta-information.
•	Pages generated using Server Side Includes. 
•	Objects served from proxy requests.
•	Objects served over an SSL connection.
•	URLs specified on the FRCANoCaching directive.

Two different directives used in the exercise are: 
1.	EnableFRCA
2.	FRCANoCaching

1.	EnableFRCA
Use this directive to enable dynamic caching using the Fast Response Cache Accelerator. 
Example: EnableFRCA On
Initial configuration file setting: EnableFRCA Off
Default setting: EnableFRCA Off

2.	FRCANoCaching
Use this directive to specify a set of URIs that is never to be cached by the Fast Response Cache Accelerator. Any URIs, that are not in this list are considered for caching. The HTTP server ignores this setting if the EnableFRCA directive is set to OFF. 
Examples:
FRCANoCaching /usergroup/*.html
FRCANoCaching /Docs/*.pdf
Initial configuration file setting: It’s not set.


Example: 
The UserID directive for website ABC is set to %%CLIENT%%, which is an environment variable. Then the Fast Response Cache Accelerator is enabled. Now the website ABC’s homepage is eligible for caching. 

User JSMITH (User ID) requests for the home page of website ABC. User JSMITH gets prompted for the user ID and password. After providing the user credentials, user JSMITH receives the home page of website ABC. FRCA places a copy of home page into the website ABS’s cache.

Now, another user JDOE (User ID), requests the home page of website ABC. User JDOE receives the home page of website ABC, without prompting for their user ID and password (The home page was served from the Fast Response Cache Accelerator’s cache). To ensure that the user JDOE gets prompted for a user ID and password, make sure that the home page is ineligible for caching. 
For example, define the home page of website ABC on the FRCANoCaching directive.

