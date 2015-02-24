# Basic Usage

## Designing a Bot

Bots are dynamically built by the framework according to a provided XML settings file. When building various bots, there is no need to change any part of the framework; you simply need to create an XML file outlining the desired components of your bot. All of the subsequent blocks should reside within a `<root>...</root>` element. The following elements are required for a full functioning bot:

#### _Defining Nodes_
Example:  

    <nodes>
        <node type='http_get'>
            <host>127.0.0.1</host>
            <port>8080</port>
            <parameters>
                <parameter name="path">c2_test.html</parameter>
            </parameters>
        </node>
    </nodes>

**`<nodes>...</nodes>`** : The container element can contain 1..x number of `<node>` elements.  

**`<node>`** : These elements must define an attribute `type` which is equivalent to the name of the beacon module's .py file located within the config.BEACON_PKG path. Within each node must also contain at minimum a `<host>` element containing the IP/URL to the target node, and `<port>` element.  

**`<parameters>`** : Each `<node>` element may also contain a `<parameters>` element. These in turn contain 0..x number of `<parameter>` elements. These elements are used to define key-value-pairs that will be parsed into a dictionary and passed to the beacon() method of the module identified by the nodes `type` attribute. As you would expect, the `<parameter>`'s name attribute will become the key, and the elements contents will become the value.  

#### _Defining Behaviors_
Example:  

    <behaviors>
        <activity>
            <min_sleep>60</min_sleep>
            <max_sleep>600</max_sleep>
            <days>
                <day>Mo</day>
                <day>Tu</day>
                <day>We</day>
                <day>Th</day>
                <day>Fr</day>
                <day>Sa</day>
                <day>Su</day>
            </days>
            <hours>
                <low_hour>0001</low_hour>
                <high_hour>2359</high_hour>
            </hours>
        </activity>
    </behaviors>    

All behavior related configurations are made within the `<behaviors>` element. Currently only a small number of behaviors are built into the bots. These are configured within the `<activity>` element. These can be configured as follows:    

**`<min_sleep>`** & **`<max_sleep>`** : These define the upper and lower limits of the randomized beaconing interval in seconds. At startup and after each beaconing iteration, the bot will determine its sleep time based upon a random number between these provided values. (other behaviors can influence this as well).    

**`<days>`** : Indicate on which days of the week your bot should beacon by providing 1..7 `<day>` elements containing the appropriate 2 digit code for the desired day of the week.    

**`<hours>`** : If you wish to restrict the times of day that the bot should beacon, you can indicate that by adding `<low_hour>` and `<high_hour>` elements with their values being a 24 hour time representation. To indicate time ranges that go over the 24-hour mark (i.e 10pm-8am), you should make sure that `low_hour` is greater than `high_hour`.    


####_Defining Modules_
Example:  

    <modules>
            <beacons>
                  <module>
                        <type>shell_command</type>
                  </module>
            </beacons>
            <commands>
                 ...
            </commands>
            <decoders>
                  <module order="1">
                        <type>rot13</type>
                  </module>
            </decoders>
            <encoders>
                 ...
            </encoders>
            <responders>
                 ...
            </responders>
    </modules>


Defining modules is simple. For each [[Controller handler|Under-the-Hood#handlers]] there is an equivalently named element. Each of these elements contain 0|1..X `<module>` elements. These in turn contain a `<type>` element whose value is equivalent to the .py file name within their respective file paths (see config.py for default paths). There are however some special controls to help:  

+ `<encoders>` and `<responders>` modules are not required. If these are left empty, the bot will use the reversed values of `<decoders>` and a copy of `<beaconers>` to populate these handlers.  
+ `<module>` elements within `<decoders>` and `<encoders>` can have an `order` attribute. This is a numeric value indicating which order these modules should be ran when decoding and encoding communications to/from the bot. The default behavior is to process them in the order they are defined within the XML file.



## Testing the Bot

Once you have configured your bot by creating an XML configuration file, you can test it for appropriate formatting as well as functionality with a variety of helper scripts. Your primary concern is going to be with the decoding/encoding chain, since certain codec modules might not play nicely together. However, I should note that one of the benefits of the modular approach is that it becomes trivial to decode c2 commands utilizing completely different methods than encoding your responses.  

#### _translator.py_

You can test your encoding/decoding using the `translator.py` script:  
    
    usage: translator [-h] -s [SETTINGS_FILE] [-f] [-c [CODEC]]

    Encode commands and decode responses interactively

    optional arguments:
      -h, --help            show this help message and exit
      -s [SETTINGS_FILE], --settings [SETTINGS_FILE]
                        The absolute path of the settings XML file from which
                        you created your bot.
      -f, --full            When decoding, fully decode in Command Objects.
      -c [CODEC], --codec [CODEC]
                        Don't go to the menu. Just run the appropriate codec.


An example of invoking the interactive translator tool is follows (Note the usage of absolute paths):  
`python translator.py -s ~/workspace/implant/test_implants/settings.xml`

          _______                  _       _             
         |__   __|                | |     | |            
            | |_ __ __ _ _ __  ___| | __ _| |_ ___  _ __ 
            | | '__/ _` | '_ \/ __| |/ _` | __/ _ \| '__|
            | | | | (_| | | | \__ | | (_| | || (_) | |   
            |_|_|  \__,_|_| |_|___|_|\__,_|\__\___/|_|   
    

        Options:
        1) Encode for sending
        2) Decode a response
        3) Decode as the bot would
        4) Encode as the bot would
        5) Exit
        
    
    []> Enter your choice: 


At this point you would need to generate or have some generated data in an appropriate [[string format|Under-the-Hood#command-format]]. Here is a small sample that I used to test my base64->JSON->rot13 decoding bot:  
`[{"test_command":"params1"},[{"test_command":{"params2a1":"val2a1","params2a2":"val2a2"}},{"test_command":"params2b"}],{"test_command":{"params3a":"val3a","params3b":"val3b"}}]`  

This example utilizes an excessive number of nested commands which currently don't have any results. However, in the future I anticipate behaviors for prerequisite commands. Let's go ahead and encode it:

    []> Enter your choice: 1
    []> Input data: 
    [{"test_command":"params1"},[{"test_command":{"params2a1":"val2a1","params2a2":"val2a2"}},                {"test_command":"params2b"}],{"test_command":{"params3a":"val3a","params3b":"val3b"}}]
    [Controller->Encoder]> encoding results...
    [Controller->Encoder]>JSON encoded to '"[{\"test_command\":\"params1\"},[{\"test_command\":    {\"params2a1\":\"val2a1\",\"params2a2\":\"val2a2\"}},{\"test_command\":\"params2b\"}],{\"test_command\":    {\"params3a\":\"val3a\",\"params3b\":\"val3b\"}}]"'
    [Controller->Encoder]>ROT-13 encoded to '"[{\"grfg_pbzznaq\":\"cnenzf1\"},[{\"grfg_pbzznaq\":{\"cnenzf2n1\":\"iny2n1\",\"cnenzf2n2\":\"iny2n2\"}},{\"grfg_pbzznaq\":\"cnenzf2o\"}],{\"grfg_pbzznaq\":{\"cnenzf3n\":\"iny3n\",\"cnenzf3o\":\"iny3o\"}}]"'
    [Controller->Encoder]>Base 64 encoded to     'Ilt7XCJncmZnX3BienpuYXFcIjpcImNuZW56ZjFcIn0sW3tcImdyZmdfcGJ6em5hcVwiOntcImNuZW56ZjJuMVwiOlwiaW55Mm4xXCIsXCJjbmVuemYybjJcIjpcImlueTJuMlwifX0se1wiZ3JmZ19wYnp6bmFxXCI6XCJjbmVuemYyb1wifV0se1wiZ3JmZ19wYnp6bmFxXCI6e1wiY25lbnpmM25cIjpcImlueTNuXCIsXCJjbmVuemYzb1wiOlwiaW55M29cIn19XSI='


    Result:

    (True, 'Ilt7XCJncmZnX3BienpuYXFcIjpcImNuZW56ZjFcIn0sW3tcImdyZmdfcGJ6em5hcVwiOntcImNuZW56ZjJuMVwiOlwiaW55Mm4xXCIsXCJjbmVuemYybjJcIjpcImlueTJuMlwifX0se1wiZ3JmZ19wYnp6bmFxXCI6XCJjbmVuemYyb1wifV0se1wiZ3JmZ19wYnp6bmFxXCI6e1wiY25lbnpmM25cIjpcImlueTNuXCIsXCJjbmVuemYzb1wiOlwiaW55M29cIn19XSI=')


This will give you some rather verbose output allowing you to see the results of each encoding function call. In the end we get a tuple indicating the overall success of the encoding process as well as the encoded data.  

To finish our test, we now want to take the encoded data and decode it as the bot would!:

    []> Enter your choice: 3
    []> Input data: 
    Ilt7XCJncmZnX3BienpuYXFcIjpcImNuZW56ZjFcIn0sW3tcImdyZmdfcGJ6em5hcVwiOntcImNuZW56ZjJuMVwiOlwiaW55Mm4xXCIsXCJjbmVuemYybjJcIjpcImlueTJuMlwifX0se1wiZ3JmZ19wYnp6bmFxXCI6XCJjbmVuemYyb1wifV0se1wiZ3JmZ19wYnp6bmFxXCI6e1wiY25lbnpmM25cIjpcImlueTNuXCIsXCJjbmVuemYzb1wiOlwiaW55M29cIn19XSI=
    [Controller->Decoder]> decoding...
    [Controller->Decoder]>Base 64 decoded to '"[{\"grfg_pbzznaq\":\"cnenzf1\"},[{\"grfg_pbzznaq\":  {\"cnenzf2n1\":\"iny2n1\",\"cnenzf2n2\":\"iny2n2\"}},{\"grfg_pbzznaq\":\"cnenzf2o\"}],{\"grfg_pbzznaq\":{\"cnenzf3n\":\"iny3n\",\"cnenzf3o\":\"iny3o\"}}]"'
    [Controller->Decoder]>ROT-13 decoded to '"[{\"test_command\":\"params1\"},[{\"test_command\":{\"params2a1\":\"val2a1\",\"params2a2\":\"val2a2\"}},{\"test_command\":\"params2b\"}],{\"test_command\":{\"params3a\":\"val3a\",\"params3b\":\"val3b\"}}]"'
    [Controller->Decoder]>JSON decoded to '[{"test_command":"params1"},[{"test_command":{"params2a1":"val2a1","params2a2":"val2a2"}},{"test_command":"params2b"}],{"test_command":{"params3a":"val3a","params3b":"val3b"}}]'


    Result:

    (True, u'[{"test_command":"params1"},[{"test_command":{"params2a1":"val2a1","params2a2":"val2a2"}},{"test_command":"params2b"}],{"test_command":{"params3a":"val3a","params3b":"val3b"}}]')  

Success! We can verify that the data body has successfully been encoded and decoded!


See [[Interacting with Bots|Basic-Usage#interacting-with-bots]] for other means of testing using the `command_generator.py` tool, and [[Building a Bot|Basic-Usage#building-a-bot]] for testing with `build.py`

## Building a Bot

The script used for packaging your bot into a stand-alone executable is `build.py`. This executable will parse your settings XML file, generate the appropriate dynamic imports (no more than what you defined!), package it with pyinstaller, and by default will pack it with UPX if available. 

#### _build.py_

    usage: build [-h] [-w [WORKING_DIR]] [-l [FRAMEWORK_LOCATION]] -s
                 [SETTINGS_FILE]
                 name

    Build portable, modular bots

    positional arguments:
      name                  The desired name of the bot.

    optional arguments:
      -h, --help            show this help message and exit
      -w [WORKING_DIR], --working_dir [WORKING_DIR]
                        The location where you want your working file and
                        output to be stored.
      -l [FRAMEWORK_LOCATION], --location [FRAMEWORK_LOCATION]
                        The location of the framework's main directory.
      -s [SETTINGS_FILE], --settings [SETTINGS_FILE]
                        The absolute path of the settings XML file from which
                        to create your bot.

Here is the command I will use to build my bot and test it by running it:

`python ~/workspace/build.py -d -w /tmp -l ~/workspace/ -s ~/workspace/implant/test_implants/settings.xml testbot && dist/testbot`  

## Interacting with Bots