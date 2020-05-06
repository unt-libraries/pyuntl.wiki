**This document is to familiarize the reader with the process of disseminating untl xml files (or file-like objects) into a variety of other formats, notably, the Dublin Core and Highwire standards. The pyuntl module is located at https://github.com/unt-libraries/pyuntl.git and it is advised you check out and read along through the code as you examine the following examples.**
## Loading Records
```python
from pyuntl.untl_structure import PYUNTL_DISPATCH
from pyuntl.untldoc import untlpydict2xmlstring, untlpy2dict

record = PYUNTL_DISPATCH["metadata"]()
title = PYUNTL_DISPATCH["title"]()
title.set_qualifier("officialtitle")
title.set_content("This is the title for the record")
record.add_child(title)
```
## Export Formats
**convert untl.xml file to python dictionary**
```python
from pyuntl.untldoc import untlxml2py
untl_dc_dict = untlxml2py(untl_filename)
#...or with a file-like object...
from io import BytesIO
untl_string = BytesIO(b'<?xml version="1.0" encoding="UTF-8"?>\n'
                      b'<metadata>\n'
                      b'  <dog>Bezos</dog>\n'
                      b'</metadata>\n')
untl_dc_dict = untlxml2py(StringIO.StringIO(untl_string))
```
**convert untl.xml to to dublin core xml**
```python
from pyuntl.untldoc import untlxml2py, generate_dc_xml
untl_dc_xml = generate_dc_xml(untlxml2py(untl_filename))
```
**convert untl.xml to to dublin core rdf**
```python
from pyuntl.untldoc import untlxml2py, dcdict2rdfpy
untl_dc_dict = untlxml2py(untl_filename)
rdf = dcdict2rdfpy(untl_dc_dict)
```
**convert untl.xml to to dublin core txt**
```python
from pyuntl.untldoc import untlxml2py, generate_dc_txt
untl_dc_dict = untlxml2py(untl_filename)
txt = generate_dc_txt(untl_dc_dict)
```
**convert untl.xml to to dublin core dict**
```python
from pyuntl.untldoc import untlxml2py
untl_dc_dict = untlxml2py(untl_filename)
```
**convert untl.xml to to Highwire xml**
```python
from pyuntl.untldoc import untlxml2py, untlpy2highwirepy, generate_highwire_xml
untl_dc_dict = untlxml2py(untl_filename)
hw_dict = untlpy2highwirepy(untl_dc_dict)
hw_xml = generate_highwire_xml(untl_dc_dict)
```
**convert untl.xml to to Highwire txt**
```python
from pyuntl.untldoc import untlxml2py, untlpy2highwirepy, generate_highwire_text
untl_dc_dict = untlxml2py(untl_filename)
hw_dict = untlpy2highwirepy(untl_dc_dict)
hw_txt = generate_highwire_text(untl_dc_dict)
```
**convert untl.xml to to Highwire dict**
```python
from pyuntl.untldoc import untlxml2py, untlpy2highwirepy
untl_dc_dict = untlxml2py(untl_filename)
hw_dict = untlpy2highwirepy(untl_dc_dict)
```
**convert untl python file to untl xml serialization**
```python
from pyuntl.metadata_generator import py2dict, pydict2xml
untl_dict = py2dict(untl_element)
untl_xml = pydict2xml(xml_filename, untl_dict)
```
**convert untl elements into a json structure**
```python
from pyuntl.untldoc import generate_untl_json
untl_json = generate_untl_json(untl_elements)
```
**convert untl json into a Python object**
```python
from pyuntl.untldoc import untljson2py
untl_json = '{"title": [{"content": "The Bronco", "qualifier": "serialtitle"}]}'
untl_py = untljson2py(untl_json)
```