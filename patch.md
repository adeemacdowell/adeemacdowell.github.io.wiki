# patch

https://www.youtube.com/watch?v=ww1UsGZV8fQ

## start/stop

Should start and stop all your patches

patch('mymodule.name').start()

test_case.addCleanup(patch.stopall)

## spec

@patch('mymodule.foo', spec=True)

picks up errors as it makes the mock look like the patched object and includes its attributes

autospec goes deeper

## return val

mock.patch('mymodule.func', return_value=True)
