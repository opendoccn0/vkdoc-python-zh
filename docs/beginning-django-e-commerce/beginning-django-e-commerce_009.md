# registers your product model with the admin site
admin.site.register(Product, ProductAdmin)
class CategoryAdmin(admin.ModelAdmin):
#sets up values for how admin site lists categories
list_display = ('name', 'created_at', 'updated_at',)
list_display_links = ('name',)
list_per_page = 20
ordering = ['name']
search_fields = ['name', 'description', 'meta_keywords', 'meta_description']
exclude = ('created_at', 'updated_at',)



