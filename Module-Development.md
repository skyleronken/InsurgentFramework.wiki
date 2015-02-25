# Module Development

The Insurgent Framework is all about the modules! For that reason I am making them as easy to make as possible. Please note that some functionality or requirements may seem funny, but there are underlying mechanisms relying upon strict adherence to the guidelines. Additionally, I have tried to anticipate future features and implement dependent behaviors accordingly (i.e `index` values in Beacons and Commands).  

Please read through the entire document including the section on [[Hooks|Module-Development#3rd-party-imports]]. Let me know if there are any bugs/typos/inconsistencies! 

## CommandObject
## Interacting with Controller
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

