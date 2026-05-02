# File: pattern/graph/__init__.py
class GraphMLRenderer(GraphRenderer):
...
def export(self, path, directed=False, encoding="utf-8"):
""" Generates a GraphML XML file at the given path.
"""
import xml.etree.ElementTree as etree
ns = "{http://graphml.graphdrawing.org/xmlns}"
etree.register_namespace("", ns.strip("{}"))
