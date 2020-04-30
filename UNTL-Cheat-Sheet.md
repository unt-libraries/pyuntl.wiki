**This document is to familiarize the reader with the process of disseminating untl xml files (or file-like objects) into a variety of other formats, notably, the Dublin Core and Highwire standards. The pyuntl module is located at https://github.com/unt-libraries/pyuntl.git and it is advised you check out and read along through the code as you examine the following examples.**
## Loading Records
```python
from pyuntl.untldoc import untlxml2py
from pyuntl.untldoc import untlxml2py, generate_dc_xml
from pyuntl.untldoc import untlxml2py, dcdict2rdfpy
from pyuntl.untldoc import untlxml2py, generate_dc_txt
from pyuntl.untldoc import untlxml2py
from pyuntl.untldoc import untlxml2py, untlpy2highwirepy, generate_highwire_text
from pyuntl.untldoc import untlxml2py, untlpy2highwirepy, generate_highwire_xml
from pyuntl.untldoc import untlxml2py, untlpy2highwirepy
from pyuntl.metadata_generator import py2dict, pydict2xml
from pyuntl.untldoc import generate_untl_json
from pyuntl.untldoc import untljson2py
```
## Export Formats
**convert untl.xml file to python dictionary**
```python
 untl_dc_dict = untlxml2py(untl_filename)
 #...or with a file-like object...
 import StringIO
 untl_dc_dict = untlxml2py(StringIO.StringIO(untl_string))
```
**convert untl.xml to to dublin core xml**
```python
untl_dc_xml = generate_dc_xml(untlxml2py(untl_filename))
```
**convert untl.xml to to dublin core rdf**
```python
untl_dc_dict = untlxml2py(untl_filename)
rdf = dcdict2rdfpy(untl_dc_dict)
```
**convert untl.xml to to dublin core txt**
```python
untl_dc_dict = untlxml2py(untl_filename)
txt = generate_dc_txt(untl_dc_dict)
```
**convert untl.xml to to dublin core dict**
```python
untl_dc_dict = untlxml2py(untl_filename)
```
**convert untl.xml to to Highwire xml**
```python
untl_dc_dict = untlxml2py(untl_filename)
hw_dict = untlpy2highwirepy(untl_dc_dict)
hw_xml = generate_highwire_xml(untl_dc_dict)
```
**convert untl.xml to to Highwire txt**
```python
untl_dc_dict = untlxml2py(untl_filename)
hw_dict = untlpy2highwirepy(untl_dc_dict)
hw_txt = generate_highwire_text(untl_dc_dict)
```
**convert untl.xml to to Highwire dict**
```python
untl_dc_dict = untlxml2py(untl_filename)
hw_dict = untlpy2highwirepy(untl_dc_dict)
```
**Load untl python file and convert it to untl xml serialization**
```python
untl_dict = py2dict(untl_element)
untl_xml = pydict2xml(xml_filename, untl_dict)
```
**Convert untl elements into a json structure**
```python
untl_json = generate_untl_json(untl_elements)
```
**Convert untl json into a Python object**
```python
untl_py = untljson2py(untl_json)
```