# factory boy

user = UserFactory.build()

user = UserFactory.create()

obj = UserFactory.stub()

user = UserFactory()

users = UserFactory.build_batch(10, first_name="Joe")  # batch

companies = Company.create_batch(3, docno=factory.Sequence(lambda n: 'QHOF-{0}'.format(n)))  # batch

first_name = factory.Faker('first_name')  # fake

email = factory.Sequence(lambda n: 'person{}@example.com'.format(n))  # docno

author = factory.SubFactory(UserFactory)  # fk

book = BookFactory.create(authors=[AuthorFactory.create()])

@factory.post_generation == CompanyFactory.create(phones=(phone1, phone2, phone3), .....)  # many to many

with factory.debug():  # debug

slug = factory.LazyAttribute(lambda o: o.name)  # o is the object being constructed in the factory, reuse it



## params example
`class ContactTypeFactory(DjangoModelFactory):`
    `class Meta:`
        `model = 'contacts.ContactType'`
        `django_get_or_create = ('code',)`

    `store = factory.SubFactory(StoreFactory)`
    `code = factory.LazyAttribute(lambda o: o.kwargs.get('type', 'cust'))`

    `class Params:`
        `kwargs = {}`