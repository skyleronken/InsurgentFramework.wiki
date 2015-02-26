# Module Development

The Insurgent Framework is all about the modules! For that reason I am making them as easy to make as possible. Please note that some functionality or requirements may seem funny, but there are underlying mechanisms relying upon strict adherence to the guidelines. Additionally, I have tried to anticipate future features and implement dependent behaviors accordingly (i.e `index` values in Beacons and Commands).  

Please read through the entire document including the section on [[Hooks|Module-Development#3rd-party-imports]]. Let me know if there are any bugs/typos/inconsistencies! 

## CommandObject  

The CommandObject class is the entity in which C2 communications are parsed into. When results of those commands are sent back to the C2 node they will also follow the format and should be parsed into CommandObjects instances again. Although the details of the CommandObject class are abstracted and from you and your bot design, if you plan on writing any C2 code it is important to understand this class.  

It contains the following properties:  
*    `name` : the name of the command module to be ran. Must correspond to those included within the settings XML.  
*    `args` : a `dict()` which contains the arguments to be passed to the command module.  
*    `success` : None/True/False value indicating unexecuted/success/failure respectively.  
*    `results` : A None or string value representing the results or error message of the executed command.  
*    `delimeter` : An optional field depending on `format_type`. Indicates how to delimit each of the main fields. See [[Format Types|Under-The-Hood#format-types]] for more details.  
*    `args_delimeter` : Another optional fields depending on `format_type`. Indicates how to delimit KVP arguments. See [[Format Types|Under-The-Hood#format-types]] for more details.  
*    `format_type` : a value 1-5 corresponding to the types of formats built into the CommandObject class. These values are indexed within `implant.command_object.CommandObject.ft_dict`. See [[Format Types|Under-The-Hood#format-types]] for more details.  

After decoding a command or response, you can parse the string into a CommandObject by passing the data into the constructor. Here is a simple example using the Delimited Dictionary format type:  

    >>> com_obj = CommandObject("|do_stuff|*arg1*val1|*arg2*val2")  
    >>> print com_obj.name
    do_stuff
    >>> print com_obj.format_type
    5  

As you can see, the constructor will intelligently determine the [[format type|Under-The-Hood#format-types]]. When converting a CommandObject back into a string, this `format_type` must be set explicitly if not defined during construction. This is really only relevant when constructing initial C2 commands utilizing an empty CommandObject. However, this also means that the data format is not dependent upon your bot settings. So your bot should transparently understand a mix of commands with varying data formats!

There are some instance methods within the CommandObject class that are utilized for transforming the CommandObject into its string equivalent. The first is `to_string()`. This method should be used when you have built a CommandObject for a C2 command. Use the `to_string()` method to turn this into the string version based upon the defined format. This can then be encoded and deployed.  

The other method is `get_results()`. This will return the body of the CommandObject as well as it the success flag and results value. These values will be stored either within the args portion of the string representation (in the case of Delimited and String formats), or within the outermost data itself as siblings to the `name`, and `args` keys within Full and Short Dictionaries.  

**Note**: Thorough testing should be done of your bot settings to ensure that your encoding mechanisms do not disturb any delimiting characters. I recommend using a simple and time testing encoder first (base64, xor), as this can turn your data into a safer format before further encoding.  

Please report any bugs or inconsistencies related to the parsing of CommandObjects to and from strings. 

## Interacting with Controller  

There should be no need for a module developer to interact with the Controller. However, it is important to know how it works. If you are developing C2 nodes, you might find it useful to instantiate your own instance of the `translator.Translator` class after having parsed the settings XML file for your bot using [[`config_parser`|Module-Development#xml-parsing-helpers]]. This would permit you an easy way to encode your messages for sending. The `Translator` class itself is a wrapper around `Controller`, which handles some of the setup for you. I will outline some of these classes relevant methods here:

#### `implant.controller.Controller`

**`get_module_class(module)`** : This static class method will take a `<module>` type object and retrieves the Class reference contained within the module.  

**`easy_import(pkg_name, module_name)`** : Given a string of a package (`implant.beacons`, etc), and the name of a module (`http_get`, etc), this static class method will dynamically import those into the runtime environment. It will then call `get_module_class` to get a reference to the Class contained within the imported module. This is used by the controller to import all of the modules defined within the settings XML file.  

**`abstract_builder(pkg_name, name_list, return_list = False)`**: This static class method will take in a list of names parsed from the settings XML file and turn it into either a dictionary or list (dependent on the `return_list` flag) and call `easy_import`. This method is used by the Controller upon construction to establish its handlers.  

**`recursive_retrieve_cmd_results`** & **`recursive_convert_to_cmd_objects`** : These functions are described in the [[Transforms|Under-the-Hood#transforms]] section.  

**`handle_*`** : Each of the handlers have a corresponding `handle_` method. For example, `handle_beacon()`, `handle_decode()`, etc. There are called in order by the overall `Controller.handle()` method. The order of execution is `beacon`, `decode`, `command`, `encode`, `reponse`. There are two transforms that occur. The first between decode and command, the second between command and encode. Details for those are described in the [[Transforms|Under-the-Hood#transforms]] section.  

#### `translator.Translator`

When writing C2 nodes and wanting to generate commands, the easiest way is to parse the settings XML file and then instantiate an instance of the `Translator` class with the resulting xml. The Translator class internally constructs an instance of Controller using these settings, effectively building and identical Controller to that which your bots have. This class has a number of useful methods:  

**`encode_for_sending(self, data)`** : This function will run the setting's 'decoding' chain in reverse, invoking the `encode()` methods. We use the defined decoding chain since some settings may choose to use different encoders for their responses than they do for their decoding of orders.  

**`decode_for_receiving(self, data)`** : This function will run the setting's 'encoding' chain in reverse, invoking the `decode()` methods.  

**`decode_as_bot(self, data)`** : Less useful to C2 except for sanity checking, this will run the setting's decoder handlers `decode()` methods in succession.  

**`encode_as_bot(self, data)`** : Like the `decode_as_bot`, except it runs the encoder chain and `encode()` methods.  

**`parse_to_cmd_objs(self, data)`** : Calls the Controller's `recursive_convert_to_cmd_objects()` method.  



## Beacons

All beacon modules must abide by the following rules:
* Reside within `implant/beacons/`.
* Inherit from the Beacon class (`implant.beacons.beacon.Beacon`).
* Define a human readable and descriptive display name:  

        class HttpGet(Beacon):
            display_name = "HTTP Download"
        ... SNIP ...  
*  Define an `index` dictionary and corresponding global variables containing the key values of all expected arguments. The value of of each key should be an explanation of the value:  

        NODE_KEY = 'node'
        PATH_KEY = 'path'
        PORT_KEY = 'port'

        class HttpGet(Beacon):
            display_name = "HTTP Download"
            index = {NODE_KEY:"IP/Host of server",PATH_KEY:"Path of file/script to request",PORT_KEY:"Port server is listening on"}

*  Define an `agnosticize(self, response)` method. This method should take the data after it has been received from the node, and trim away all of the protocol specific data and package it into the appropriate string to be passed on to the decoders:  

        def agnosticize(self, response):
            # chomp the last crlf from http
            clean_response = response.rstrip('\n')
            return clean_response
        ... SNIP ...
        def beacon(self,arguments):
            success = True
        ... SNIP ...
            return (success, self.agnosticize(data))
* Define a `beacon(self, arguments)` method which will be called by the beacon handlers. It should handle all of the connecting, error checking, request sending/receiving and call `self.agnosticize()` on whatever data is returned from the C2 Node. The arguments provided are retrieved from the config.NODES list, which in turn is parsed from the settings XML file's `<parameter>` elements. This method **must** return a tuple containing a True/False value indicating success, followed by a string of results data. If a False value is provided for success, the results can and should be any error feedback. When the success value is True, the results data should be the agnosticized response.  

        return (success, self.agnosticize(data))

* Define a `send_response(self, arguments, results)` method which receives arguments like those sent to `beacon()`, and the encoded results of the executed commands. This method should handle all of the sending of the results back to the defined node. It should return a True or False success value.


## Codecs

All codec modules must abide by the following rules:
* Reside within `implant/ifcodecs/`.
* Inherit from the Codec class (`implant.ifcodecs.codec.Codec`).
* Not conflict with any built-in python package/module names.
* optionally define a `full_body_encode` True/False class variable. This will help the handler know if it needs to encode each element of a dictionary, or if it should encode the entire dictionary body. 
* Define a human readable and descriptive display name:  

        class Base64C(Codec):
            display_name = "Base 64"
            full_body_encode = False
        ... SNIP ...  
* define a `decode(self, data)` method which expects a string and decodes it appropriately into another string, dictionary or list. It should then return that value.  
* define an `encode(self, data)` method which expects a string, dictionary or list and encodes it accordingly. It should then return that encoded value.  


## Commands

All command modules must abide by the following rules:
* Reside within `implant/commands/`.
* Inherit from the Codec class (`implant.commands.command.Command`).  
* Define a human readable and descriptive display name:  

        class ShellCommand(Command):
            display_name = "Execute Shell Command"
        ... SNIP ...  
*  Define an `index` dictionary and corresponding global variables containing the key values of all expected arguments. The value of of each key should be an explanation of the value:  

        COMMAND_LINE = 'cl'

        class ShellCommand(Command):
            display_name = "Execute Shell Command"
            index = {COMMAND_LINE:"Command Line"}
        ... SNIP ...
* Define an `execute(self, args)` method which will be called by the command handler. The the arguments are obtained from the CommandObject that was constructed based off of the decoded commands received from the C2 node. All functionality of the desired command should occur or be called by `execute()`. The method should return a tuple containg a success True/False value, as well as the corresponding results of the command or error message. Please read about [[Threading|Module-Development#threading]] if your command will run in a blocking manner for an extended period of time.  

## Threading

Some commands need to be ran as jobs which intend to be started and stopped at different times. Writing a Command module normally would cause your bot to hang while this process executed preventing the execution of other commands as well as sending the results back. In order to make this easy, the Insurgent Framework has some helper methods to create, track and kill async or multi-threaded commands. All of these helpers are found within `thread_master`.  

**`StoppableThread` Class** : This class inherits from `threading.Thread`. It implements a `stop` flag to allow you to kill the Thread within the context of your Command module. Some Commands wish to be ran indefinitely. Python does not naturally allow a method to stop an indefinite thread without killing the entire process. This Class provides an implementation to do so. Whenever a `StoppableThread` is craeted, it will add itself to the `args` dictionary passed at construction or through the `run_in_thread` function. This makes the thread (and therefore the 'stopped()' method) available to the executing function. Here is an example from the Syn Flood module:  

    ... SNIP ...
    def do_flood(args):
        d_host = args[D_HOST_KEY]
        d_port = args[D_PORT_KEY]
        rand_src = args.get(RAND_SRC_KEY) or False
        try:
            while not args[THREAD_KEY].stopped():
    ... SNIP ...  

You can see here that the `do_flood` function is running in a `StoppableThread` instance. It does an indefinite `while` loop where the `stop` flag is checked by the `stopped()` method of the thread instance.

**`run_in_thread(func,args=dict())`**: This function receives another function, as well as its arguments list as input. It will then create an installed of `StoppableThread`, daemonize it, and run the thread. It then stores this within the global `thread_master.threads` dictionary with the key being the thread's generated or defined name. Here is an example from the `reverse_shell` command:  

    ... SNIP ...
    def execute(self, args):
        
            success = True
            results = ""
        
            success, results = run_in_thread(send_reverse_shell,args=args)
        
            return success, results
        
    def send_reverse_shell(args):
    ... SNIP ...  


**`list_threads()`** : This will return a `list` of the thread keys that are currently stored in `thread_master.threads`.  

**`stop_thread(name)`**: This will stop the tread based on the corresponding key retrieved from `list_threads()`.  

**`set_thread_name(old_name, new_name)`** : This will change the name of the thread and therefore the key within `thread_master.threads`.  

**`get_thread(name)`** : Retrieve the `StoppableThread` object for the provided key. This is not recommended since you should not need to interact with a thread directly. However, this function is provided for convenience.  

## 3rd Party Imports  

Some modules may require additional imports that are not native to the standard Python library. Even though you may have these installed on your system PyInstaller needs some help to process these imports. This occurs because all of the modules themselves are considered _hidden imports_. Ensuring that 3rd party imports are packaged with their dependents we must create a hook file.  

I will use the json library as my example for these steps:

1. Create a file called `hook-[import_module_name].py`.  

      `hook-json.py`

2. Define which modules within that library are necessary. In this example my `jsonc.py` codec explicitly uses `dumps()` and `loads()`:  

      `hiddenimports = ['json','json.loads','json.dumps']`  


3. Make sure it is placed within the `hooks` directory in the frameworks base directory.  

 PyInstaller has some great documentation on it [here](http://pythonhosted.org/PyInstaller/#using-hook-files) if there are any other questions on creating hook files.

## XML Parsing Helpers 

A number of XML parsing helpers are present within `config_parser.py`:  

**`get_xml(config_filename)`** : Wraps around ElementTree to import an XML file and return the contents of the `<root>` node.  

**`parse_decoders(xml)`, `parse_beacons(xml)`, `parse_commands(xml)`...etc** : These helpers will take the output from `get_xml()` and return a strings list of the corresponding module names. You can then in turn use these results to instantiate an instance of `Controller` and make the subsequent function: `handle_encode()`, `handle_decode()`, `handle_command()`, etc. This gives you the power of the `Controller` within the context of a stand alone script or custom C2/LP application.

## Utility Methods

If at any time there is generic information that you are trying to extract from the host, or other simple functions that many other modules would find useful, they can be included within helper modules located within `util/...`.
