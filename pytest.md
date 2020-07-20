 Adam Parkin - [https://www.youtube.com/channel/UCRjnjPqSWVn2e0EQxQlZEzw/videos](https://www.youtube.com/channel/UCRjnjPqSWVn2e0EQxQlZEzw/videos)

## pytest coverage

pytest -s -q -x --failed-first

py.test --cov=knaps.stock

py.test --cov=knaps.purchasing.sales.views

pytest -q C:\Dev\knaps\knaps\purchasing\sales\tests\views --cov=knaps.purchasing.sales.views

pytest -q C:\Dev\knaps\knaps\purchasing\sales\tests\views --cov=knaps.purchasing.sales.views --cov-report=html

--durations=3 # gives you the 3 slowest tests

pytest -k "notes" # filters all tests by "notes"

 -s                    Show Output, do not caputure

 -q, --quiet           Less verbose

 -x                    Stop after first failure


pytest -x # stop after first failure

--ff,--failed-first- to run the failures first and then the rest of the tests.

### approx
>>> from pytest import approx

>>>0.1 + 0.2 == approx(0.3)

True