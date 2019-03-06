This tutorial will teach you how to write your own service. We will implement a labelizer that receives documents and labels it with a topic (e.g. "I like tomatoes" might receive the labels "fruit" and "red"). 

### BaseService

To begin with, each service derives from `BaseService` and needs to implement the `on_message` method. The service must also be instantiated when the script is called.

```python3
from roxcomposer import base_service


class YourService(base_service.BaseService):
    def __init__(self, params=None):
        super().__init__(params)

    def on_message(self, msg, msg_id):
        return self.dispatch(msg)


if __name__ == '__main__':
    kwargs = None
    if len(sys.argv) > 1:
        kwargs = json.loads(sys.argv[1])

    service = YourService(kwargs)

```

The constructor's `params` object is important to initialize the service with its proper parameters. It is implemented as a dictionary containing all necessary information to run the service. That's mainly port and IP address on which the service should be reached and can be extended with other settings, e.g. concerning logging. You can easily set this parameters using the GUI. See [How to Use a Service](https://github.com/droxit/ROXcomposer-gui/wiki/02-How-to-Use-a-Service#adding-the-parameters-in-the-gui) for details.

With the `on_message()` function, you are able to define what should happen to a received message before dispatching it to the following services in the pipeline. The `msg` parameter is simply a string containing any information you like, whereas `msg_id` contains its unique identifier. 

### Let's Write a Labelizer!

Now, let's write a service labelling incoming messages. For this example, we assume a message to be a JSON-formatted string containing a `document` key. Note that in general a message can have any structure you prefer.

As a first step, we set some default parameters if none were provided. In this case, we set `port` and `ip` address as well as a unique name, corresponding logging information and an input file path.

```python3
from roxcomposer import base_service

class Labelizer(base_service.BaseService):
    def __init__(self, params=None):
        self.filepath = "labeled_words.json"
        if params is None:
            params = {
                "ip": "127.0.0.1",
                "port": 4010,
                "name": "labelizer",
                "logging": {
                    "filename": "pipeline.log",
                    "level": "DEBUG"
                }
            }
        super().__init__(params)
        if 'filepath' in params:
            self.filepath = params['filepath']


if __name__ == '__main__':
    kwargs = None
    if len(sys.argv) > 1:
        kwargs = json.loads(sys.argv[1])

    service = Labelizer(kwargs)
```

Nice! Now the Labelizer will have some default parameters if the user does not provide them. If you are working with the GUI, however, this will not be necessary because each service is retrieved locally from corresponding `service_name.json` file containing this parameters. See [Create a Service](https://github.com/droxit/ROXcomposer-gui/wiki/Services#2---create-new-service)) for details. Note that the Labelizer uses a `filepath` parameter indicating the file where our labels and their associated words are stored.

### Message handling

Of course we need to do something with the messages we receive. Here, we assume that the message has the following structure:
```python3
{
    "document": "I like tomatoes"
}
```

The `on_message` method might look like this:

```python3
    def on_message(self, msg, msg_id):
        label_data = self.get_label_data() # get the labels and their associated terms
        dispatch_msg = msg
        self.logger.info("received message: {} ".format(msg))

        try:
            dispatch_msg = json.loads(msg) # create a json object from the message string
            document = dispatch_msg["document"] # read the document that should be labelled
            dispatch_msg["labels"] = []
            
            # check all labels, if any term matches: label the document 
            for item in label_data: 
                term = label_data[item]["term"]
                label = label_data[item]["label"]
                if term in document:
                    dispatch_msg["labels"].append(label)

            dispatch_msg = json.dumps(dispatch_msg) # convert back to string

        except json.decoder.JSONDecodeError:
            self.logger.error("could not read incoming message as json: {}".format(msg))

        self.logger.info("dispatching message: {}".format(dispatch_msg))
        return self.dispatch(dispatch_msg)
```

Now, we have labelled the document with appropriate topics (hopefully) and have provided some logs to track the message status and document potential errors.

Here is the `get_label_data` function that the `on_message` function uses:
```python3
    def get_label_data(self):
        try:
            with open(self.filepath) as f:
                label_data = json.load(f)
                f.close()
                return label_data
        except FileNotFoundError:
            self.logger.error("could not find file {}".format(self.filepath))
```

As you can see this function uses a filepath to load the list of labels. The json file containing the labeled words might look like this:

```json
{
 "item1": {
     "term": "tomato",
     "label": "fruit"
 },
 "item2": {
     "term": "cucumber",
     "label": "vegetable"
 },
 "item3": {
     "term": "tomato",
     "label":"red"
 }
}
```

To test the labelizer save this json file and provide its filepath as a `filepath` parameter in the [next step](https://github.com/droxit/ROXcomposer-gui/wiki/02-How-to-Use-a-Service).

### Add in ROXcomposer

To learn how to connect your service to the ROXcomposer read the [How to Use a Service](https://github.com/droxit/ROXcomposer-gui/wiki/02-How-to-Use-a-Service) tutorial.

### Full code

`labelizer.py`:
```python3
import json
from roxcomposer import base_service


class Labelizer(base_service.BaseService):
    def __init__(self, params=None):
        self.filepath = "labeled_words.json"
        if params is None:
            params = {
                "ip": "127.0.0.1",
                "port": 4010,
                "name": "labelizer",
                "logging": {
                    "filename": "pipeline.log",
                    "level": "DEBUG"
                }
            }
        super().__init__(params)
        if 'filepath' in params:
            self.filepath = params['filepath']

        self.msg = ''
        self.listen()

    def on_message(self, msg, msg_id):
        self.msg = msg
        self.logger.info("received message: {} ".format(msg))

        label_data = self.get_label_data() # get the labels and their associated terms
        dispatch_msg = msg

        try:
            dispatch_msg = json.loads(msg) # create a json object from the message string
            document = dispatch_msg["document"] # read the document that should be labeled
            dispatch_msg["labels"] = []
            
            # check all labels, if any term matches: label the document 
            for item in label_data: 
                term = label_data[item]["term"]
                label = label_data[item]["label"]
                if term in document:
                    dispatch_msg["labels"].append(label)

            dispatch_msg = json.dumps(dispatch_msg) # convert back to string

        except json.decoder.JSONDecodeError:
            self.logger.error("could not read incoming message as json: {}".format(msg))

        self.logger.info("dispatching message: {}".format(dispatch_msg))
        return self.dispatch(dispatch_msg)


    def get_label_data(self):
        try:
            with open(self.filepath) as f:
                label_data = json.load(f)
                f.close()
                return label_data
        except FileNotFoundError:
            self.logger.error("could not find file {}".format(self.filepath))

if __name__ == '__main__':
    kwargs = None
    if len(sys.argv) > 1:
        kwargs = json.loads(sys.argv[1])

    service = Labelizer(kwargs)

```

`labeled_words.json`:
```json
{
 "item1": {
     "term": "tomato",
     "label": "fruit"
 },
 "item2": {
     "term": "cucumber",
     "label": "vegetable"
 },
 "item3": {
     "term": "tomato",
     "label":"red"
 }
}
```
