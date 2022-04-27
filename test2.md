
Fast Response Cache Accelerator information to document:
Improves performance for the HTTP Server by caching files. When? When serving text and images. But
only when a connection is not secure. What isn’t cached: dynamic pages, protected pages. Where files
are cached: in TCP/IP.
Some more info about Fast Response Cache Accelerator:
Files are cached in TCP/IP. So, they aren’t served from HTTP Server when they are cached. The first
time that a file is served, though, it is served from the HTTP server, not the cache in TCP/IP.
You don’t have to list files to go in the cache. Files are automatically loaded into the cache.
What can’t be added to the cache: Dynamically generated content, files containing meta-information,
pages generated using Server Side Includes, objects served from proxy requests, objects served over an
SSL connection, URLs specified on the FRCANoCaching directive.
Once a file is loaded into FRCA, it is accessible and doesn’t require
authentication. BUT You have to explicitly configure the HTTP Server to prevent files that
require authentication from being loaded into the Cache Accelerator. You use the FRCANoCaching
directive to do that.Here’s an example to include in the documentation:
Example
The UserID directive for web site ABC is set to %%CLIENT%%.(an environment variable).
The Fast Response Cache Accelerator is enabled.
The home page of web site ABC is eligible for caching.
User JSMITH (JSMITH is their ID.) requests the home page of web site ABC. JSMITH gets prompted for
their user ID and password. The person provides it and JSMITH receives the home page of web site
ABC.
FRCA places a copy of the home page into it’s cache.
Now another user, JDOE, requests the home page of web site ABC.
JDOE (JDOE is their ID.) receives the home page of web site ABC even though they weren’t
prompted for their user ID and password. (The home page was served from the
Cache Accelerator’s cache.)
To ensure that JDOE is prompted for a user ID and password, make sure that the
home page is ineligible for caching. You could, for example, define the home page
of web site ABC on the FRCANoCaching directive.
The user has to be able to enable and configure Fast Response Cache Accelerator. There are two
different ways to do it:
The first way is in the httpd.conf configuration file: Open the configuration file. Then, Set the EnableFRCA
directive to “on”. In the configuration file, the user needs to then specify the FRCAXXX directives that are
described elsewhere.
The second way is with the Configuration and Administration Forms:
Have the user go to the front page of their HTTP Server. Then, click Configuration and Administration
Forms. Click Fast Response Cache Accelerator. Click Enable Fast Response Cache Accelerator, which
turns dynamic caching on. Next configure the Fast Response Cache Accelerator by using the
appropriate options (They have the same function as the directives in the httpd.conf file). Tell the user to
see the online help for info about each option. Lastly, restart HTTP Server to use the new settings.
Here are the two directives used with this exercise:
EnableFRCA: Used to enable dynamic caching using the Fast Response Cache
Accelerator.
Example: EnableFRCA On
Initial configuration file setting: EnableFRCA Off
Default setting: EnableFRCA Off
FRCANoCaching: Use the directive to specify a set of URIs that is never to be cached by the Fast
Response Cache Accelerator. Any URIs that aren’t in this list are ones that are considered for caching. If
the EnableFRCA directive is set to off, the HTTP server ignores this setting.
Examples:
FRCANoCaching /usergroup/*.html
FRCANoCaching /Docs/*.pdf
Initial configuration file setting: It’s not set.