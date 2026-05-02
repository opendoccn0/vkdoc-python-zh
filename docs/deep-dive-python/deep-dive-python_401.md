# Parse the XML data
root = ET.fromstring(xml_data)
for element in root:
print(f"Tag: {element.tag}, Attribute: {element.attrib}, Text: {element.text}")
"""Output:
Tag: child, Attribute: {'name': 'child1'}, Text: Text1
Tag: child, Attribute: {'name': 'child2'}, Text: Text2
Tag: sibling, Attribute: {'name': 'sibling1'}, Text: Text3
Tag: sibling, Attribute: {'name': 'sibling2'}, Text: Text4
"""
```

In this example, we parse a simple XML string that includes two different types of tags: `<child>` and `<sibling>`. We then iterate over all elements in the root, printing their tags, attributes, and text content.

The below open source examples illustrate the usage of the etree module to work with XML:

```
