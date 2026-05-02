# Define type for node edges (float).
root = etree.Element(ns + "graphml")
root.insert(0, etree.Element(ns + "key", **{
"id": "node_label", "for": "node", "attr.name": "label", "attr.type": "string"
}))
root.insert(0, etree.Element(ns + "key", **{
"id": "edge_weight", "for": "edge", "attr.name": "weight", "attr.type": "double"
}))
