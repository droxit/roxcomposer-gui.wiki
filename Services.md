This page explains how to edit and create services on the **Services** page.


## 1 - Edit service

For this tutorial, the delay service has been selected:


![delay service detail view](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/service_detail.png?raw=true)


Here you can **start** the service on the ROXcomposer, **watch** it to enable **logging** or **edit its parameters**.

### Parameters

To **edit the parameters** of a service simply click on them, make your changes and then press the save button in the lower right corner.


![edit service parameters](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/edit_service_detail.png?raw=true)

Be careful with `"` characters inside string parameters, as this is not json readable - use `'` instead.
If you are 

### Custom Parameters

To **add custom parameters** or delete them use the plus and minus buttons.

**Attention**:
* If you are trying to create a custom json parameter that is not json-readable format it will be interpreted as a string!
* The parameter keys must be **unique** 

### 2 - Create new service

**To be added**

Required fields:
* IP: IPv4 address of service (four numbers between 0 and 255 separated by a dot, e.g. 12.13.14.15).
* Port: Port number to be used (number between 1 and 65535).
* Name: Name of service (is also used as name of corresponding JSON file).
* Classpath: Classpath of service implementation.

Optional fields:
* Output: Path to local file to which service output should be written.

### 3 - Good to know

The default folder to store services is `/path/to/project/roxgui/services`.
If you want to change this ajust the path in the config.ini file's "ServiceDir" tag.
