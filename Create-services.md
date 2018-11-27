Default folder to store services: /path/to/project/roxgui/services.

Adjust path in config.ini file's "ServiceDir" tag (if necessary).

Create new service from scratch via "New service" panel in main view. This service is stored in specified service folder.

Required fields:
* IP: IPv4 address of service (four numbers between 0 and 255 separated by a dot, e.g. 12.13.14.15).
* Port: Port number to be used (number between 1 and 65535).
* Name: Name of service (is also used as name of corresponding JSON file).
* Classpath: Classpath of service implementation.

Optional fields:
* Output: Path to local file to which service output should be written.