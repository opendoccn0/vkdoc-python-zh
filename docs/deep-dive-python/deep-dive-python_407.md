# Export nodes.
for i, n in enumerate(self.graph.nodes):
m[n.id] = "node%s" % i
x = etree.SubElement(g, ns + "node", id=m[n.id])
x = etree.SubElement(x, ns + "data", key="node_label")
if n.text and n.text.string != n.id:
x.text = n.text.string
