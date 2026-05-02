# sets values for how the admin site lists your products
list_display = ('name', 'price', 'old_price', 'created_at', 'updated_at',)
list_display_links = ('name',)
list_per_page = 50
ordering = ['-created_at']
search_fields = ['name', 'description', 'meta_keywords', 'meta_description']
exclude = ('created_at', 'updated_at',)
