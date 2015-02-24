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

## Testing the Bot
## Building a Bot
## Interacting with Bots