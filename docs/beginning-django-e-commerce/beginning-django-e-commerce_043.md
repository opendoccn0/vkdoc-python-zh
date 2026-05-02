# if test cookie worked, get rid of it

if request.session.test_cookie_worked():

request.session.delete_test_cookie()

url = urlresolvers.reverse('show_cart')

return HttpResponseRedirect(url)

else:

