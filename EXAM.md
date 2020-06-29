# Lambda

            mylambda = lambda x: f"{x}{x}"
            print(mylambda(5))
            >> 55

# Regular Expressions

https://regex101.com/r/cO8lqs/4

https://www.w3schools.com/python/python_regex.asp


# Middleware

`MIDDLEWARE = [`
    `'knaps.util.middleware.SentryMiddleware',`
`]`

## eg

class SentryMiddleware(MiddlewareMixin):

    def process_request(self, request):

        with configure_scope() as scope:
            user = get_sentry_user(request)
            scope.user = user
            scope.set_tag('knaps_version', settings.VERSION_NAME)

# Admin

https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/Authentication