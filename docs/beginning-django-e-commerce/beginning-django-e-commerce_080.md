# 遍历关键词

for word in words:

products = products.filter(Q(name__icontains=word) |

Q(description__icontains=word) |

Q(sku__iexact=word) |

Q(brand__icontains=word) |

Q(meta_description__icontains=word) |

Q(meta_keywords__icontains=word))

results['products'] = products

return results



