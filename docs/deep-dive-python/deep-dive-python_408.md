# Export edges.
for i, e in enumerate(self.graph.edges):
x = etree.SubElement(g, ns + "edge", id="edge%s" % i, source=m[e.node1.id], target=m[e.node2.id])
x = etree.SubElement(x, ns + "data", key="edge_weight")
x.text = "%.3f" % e.weight
