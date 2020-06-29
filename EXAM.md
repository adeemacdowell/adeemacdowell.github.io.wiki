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

`class SentryMiddleware(MiddlewareMixin):`
    `def process_request(self, request):`
        `from knaps.util.helpers import get_sentry_user`

        `with configure_scope() as scope:`
            `user = get_sentry_user(request)`
            `scope.user = user`
            `scope.set_tag('knaps_version', settings.VERSION_NAME)`
