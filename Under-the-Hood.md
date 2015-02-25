# Under the Hood

## Base and Controller

#### _base.py_ ####

The `implant.base.py` file acts as the `main()` for each bot. It's responsibility is to:  

1. Load the bot configurations  
2. Build the Controller  
3. Start the beaconing loop  
4. Catch any uncaught exceptions  

**Loading the bot configurations**  

`base.py` will look to see if a command-line argument has be passed. This argument is expected to be the path to a settings XML files. If none is provided, it will look for a file within its same directory named _config.DEFAULT_CONFIG_FILE_ (which defaults to 'settings.xml'). During the build process the `build.py` script will take a copy of the provided settings XML file and include a copy of it within the packaged executable with the name of _config.DEFAULT_CONFIG_FILE_'s value. After that, it will attempt to parse the XML file using the helper functions available in `config_parser.py`.  

Upon successful parsing the bot will then generate a host specific UUID utilizing the uuid1() method. This method utilizes hardware MAC addresses and other static values to generate a identifier unique to the host running the bot.  

All of these configurations are shared across the bot framework by importing `config.py` via `import config`. This allows for global configurations to be dynamically set and adjusted without altering the actual python runtime globals.  

**Build the Controller**  

The `implant.controller.Controller` class is where most of the modular magic happens. The Controller follows the Application Controller pattern by defining [[Handlers|Under-the-Hood#handlers]] for each of the categories of modules (commands, beacons, encoders, decoders, responders). The class itself has a number of static helper functions that assist other tools (like `translator.py` and `command_generator.py`) in calling individual handlers, dealing with the dynamic imports, or resolving module class instances. When the Controller is built by `base.py` it takes the parsed modules list and builds the handlers (which will be discussed in the [[Handlers|Under-the-Hood#handlers]] section).  

**Start the beaconing loop**  

With the Controller successfully built, `base.py` will call `controller.beacon()` which is a facade which in turn triggers the first handler within Controller. After each beacon iteration, control is returned to `base.py` where it checks config.CONTINUE_BEACON to see if it should continue, or if the bot should exit. If it continues, it will calculate a sleep time and wait to beacon once again.  

**Catch any uncaught exceptions**  

Because we don't want our bot to crash based off of unexpected inputs, DoS attempts, tampering attempts, etc, `base.py` catches all uncaught exceptions and causes the bot to continue "gracefully".


## Handlers  

Each handler contains a reference to a module class. When its time to call the functionality of that class, the Controller will instantiate an instance of the class and run the corresponding and appropriate method.  

There is a handler for each of the following module types:  
**beacons** & **config.BEACONS** : A map of node types to their corresponding module class. This handler will loop through the config.NODES list which defines where and how to request C2 commands. Default behavior is to attempt to beacon to these nodes in succession. Only upon failure does the next node get attempted. Once a node is successfully beaconed to, the handler stops execution and passes the results on to the `decoders` handler. It is therefore accurate to classify successive nodes as back-ups to the first.  

**decoders** & **config.DECODERS** : A list of decoder module classes. These are executed in order. Each decoder class will execute it's `decode()` method recursively on all strings, elements of a list/tuple, and both keys and values of a dictionary. The decoders and the handler have no intelligence in detecting what is considered fully decoded. It will simply execute until completed. Each `decode()` is expected to return a string, list or dictionary. It therefore becomes rather complex and dependent upon both the module developer and anybody utilizing those modules to thoroughly test how certain decoders work in succession. Additionally, testing should be done to ensure that encoding utilizing the inverse of the decoding chain either works appropriately, or an alternative is explicitly defined within the settings XML file. The decoder should return a list of strings or dictionaries. Any lists will be interpreted as sub-execution blocks and not as commands.

**commands** & **config.COMMANDS** : This is a map where each key is the name or reference to a command (as defined within CommandObject.name). Prior to the commands handler being called, a transform is made by parsing each dictionary or string returned from the decoders handler. These are transformed into CommandObjects via its constructor. Once these are constructed, the commands handler will execute each CommandObject and store its results within the CommandObject itself. Currently there are no behaviors for failed command execution, or handling of sub-execution blocks, however the command handler recursively attempts to execute each element found within a list.

**encoders** & **config.ENCODERS** : The encoders handler calls the same recursive function as decoders. Prior to the handler being called, it collects the results string from each executed CommandObject and builds them into an object to be encoded. The minor difference between the decoders and encoders handler is that it looks within the codec module and passes in the `full_body` flag if set. This tells the encoding function to encode the entire data body rather than trying to iterate through each element. This is really only necessary when utilizing a codec that decodes a string into a dictionary or other non-string element.  

**responders** & **config.RESPONDERS** : The responders handler works like the beacons handler. In the future there are plans for dynamically determining which nodes to respond to.

## Transforms

There are two transforms to be aware of since these are the most likely culprits for any framework, non-module, non-implementation based errors in encoding/decoding/sending/receiving. With that being said, they mostly rely upon CommandObjects constructor and instance methods which implement some specific formatting guidelines:  

`Controller.recursive_convert_to_cmd_objects()` : This function attempts to convert decoded dictionaries and strings into [[CommandObjects|Module-Development#commandobjects]]. It does this by recursively iterating through any lists/tuples returned by the decoder handler, and passing in each element to the CommandObject constructor. There are no sanity checks for the resulting objects, and therefore could cause potential issues.  

`Controller.recursive_retrieve_cmd_results()` :  This function simply recursively iterates through the list(s) and sublist(s) of CommandObjects executing and returned by the commands handler. For each element it will call the `CommandObject.get_results()` instance method and append those results to an overall aggregated results list to be passed to the encoders handler.

## Modules
## Packing
## Command Format