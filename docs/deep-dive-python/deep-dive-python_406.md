# Map Node.id => GraphML node id.
m = {}
g = etree.SubElement(root, ns + "graph", id="g", edgedefault=directed and "directed" or "undirected")
