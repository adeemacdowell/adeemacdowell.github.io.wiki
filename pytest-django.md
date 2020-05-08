from pytest_django.asserts import assertTemplateUsed

pip install pytest-xdist

pytest -n <number of processes>

DB is set up once, state is rolled back for each test

By  defaultpytest-djangowill  set  up  the  Django  databases  the  first  time  a  test  needs  them.   Once  setup  thedatabase is cached for used for all subsequent tests and rolls back transactions to isolate tests from each other. This isthe same way the standard Django TestCase uses the database. Howeverpytest-djangoalso caters for transactiontest cases and allows you to keep the test databases configured across different test runs

--reuse-db

does not setup new db for next run, continues on rollbacks with initial db

mailoutbox- A clean email outbox to which Django-generated emails are sent.
