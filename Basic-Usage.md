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



## Testing the Bot
## Building a Bot
## Interacting with Bots