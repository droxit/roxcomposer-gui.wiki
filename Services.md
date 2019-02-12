This page explains how to edit and create services on the **Services** page.


## 1 - Edit service

To edit an existing service select it using the right hand menu:

![delay service detail view](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/service_detail.png?raw=true)

Once you have selected an existing service, you can **start** the service, **watch** it to enable **logging** or **edit its parameters**.

### Parameters

To **edit the parameters** of a service, simply click on them, make your changes and then press the save button in the lower right corner.

![edit service parameters](https://github.com/droxit/ROXcomposer-gui/blob/master/tutorial_imgs/edit_service_detail.png?raw=true)


Be careful with `'` characters inside string parameters because they are not JSON readable. Use `'` instead.

### Custom parameters

To **add custom parameters** or delete them, use the plus and minus buttons.

**Attention**:
* If you are trying to create a JSON parameter that is not properly formatted, it will be interpreted as a string.
* The key parameters must be **unique**. 

## 2 - Create new service

You can create your own service by clicking the 'add service' button, which will create an empty template with a few required parameters. Note that the **service name** is also its unique identifier.

Required fields:
* IP: IPv4 address of service (four numbers between 0 and 255 separated by a dot, e.g. 12.13.14.15).
* Port: Port number to be used (number between 0 and 65535).
* Name: Name of service (is also used as name of corresponding JSON file).
* Classpath: Classpath of service implementation.

If you have an absolute **path** to your service file change the key 'Classpath' to 'Path'. 

Optional fields:
* Output: Path to local file to which service output should be written.

## 3 - Good to know

The service name is its unique identifier. Using an existing name will overwrite that service.

The default folder to store services is `/path/to/project/roxgui/services`.
If you want to change, it adjust the path in the config.ini file's "ServiceDir" tag.

