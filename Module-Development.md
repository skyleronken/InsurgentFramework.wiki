# Module Development

## CommandObject
## Interacting with Controller
## Beacons
## Codecs
## Commands
## Threading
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

