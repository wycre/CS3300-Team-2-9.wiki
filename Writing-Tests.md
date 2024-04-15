## Unit Tests
Unit tests are used to test the individual parts of a Django app. They are important to know if everything is working as it is supposed individually. this helps to pinpoint any problems you may encounter. Generally, unit tests go in the tests.py file of your app.

### TestCase
This is the most important import when it comes to testing
```
from django.test import TestCase
```
TestCase is responsible for creating a new database when running unit tests. This ensures the things you already have created won't be affected by the testing.\

To use it, you pass TestCase into the class and then start creating the tests. This example is from [this very useful website](https://realpython.com/testing-in-django-part-1-best-practices-and-examples)
```
from django.test import TestCase
from whatever.models import Whatever

# models test
class WhateverTest(TestCase):

    def create_whatever(self, title="only a test", body="yes, this is only a test"):
        return Whatever.objects.create(title=title, body=body, created_at=timezone.now())

    def test_whatever_creation(self):
        w = self.create_whatever()
        self.assertTrue(isinstance(w, Whatever))
        self.assertEqual(w.__unicode__(), w.title)
```

### Writing Unit Tests
Inside the class, unit tests are generally written via creating an object, followed by testing to see if they work. As you can see above, they created 'whatever' and then they tested to see if it was working correctly.\
The three things that generally need to be tested (at least for our purposes) are
- models
    - An example of testing the model is shown up above, in 'test_whatever_creation'. The  main method of testing involves using [assertEqual and 
assertTrue](https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertEqual)
- views
    - views use 'reverse' in order to be able to get the information from the view. It should look something like this
```
from django.test import TestCase
from whatever.models import Whatever
from django.core.urlresolvers import reverse

    # note that this is inside the class 'WhateverTest'
    def test_whatever_list_view(self):
        w = self.create_whatever()
        url = reverse("whatever.views.whatever")
        resp = self.client.get(url)

        self.assertEqual(resp.status_code, 200)
        self.assertIn(w.title, resp.content)
```
- forms
    - form testing builds the information for the form and then checks that the form is or isn't valid
```
def test_valid_form(self):
    w = Whatever.objects.create(title='Foo', body='Bar')
    data = {'title': w.title, 'body': w.body,}
    form = WhateverForm(data=data)
    self.assertTrue(form.is_valid())

def test_invalid_form(self):
    w = Whatever.objects.create(title='Foo', body='')
    data = {'title': w.title, 'body': w.body,}
    form = WhateverForm(data=data)
    self.assertFalse(form.is_valid())
```

### Coverage
Coverage tells you how much of the codebase you have tested, you can use coverage by going in your VM and running
```
python3 -m pip install coverage
```
on the command line. This will install coverage in your VM

To use coverage when running tests use
``` coverage run manage.py test ```
Then to get the coverage results on the command line use
``` coverage report ```
or use
``` coverage html ```
to get a link that shows everything on a browser

To get more in depth information the coverage.py documenation can be found [here](https://coverage.readthedocs.io/en/latest)


## Integration Tests
We use Selenium for our integration testing. All tests are to be placed inside the `journal_app/tests` directory.

Each integration test should be placed inside its own file (e.g. `test_forms_journal_integration.py`).
- Test files MUST start with `test_`
- Test files SHOULD contain the name of the modules that it tests
- Test files SHOULD include `_integration` at the end to separate it from unit tests.

### Common Imports
```python
from django.test import TestCase
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.support.wait import WebDriverWait
```

Tests should take the following format:
```python
class TestName(TestCase):
    """Description of test"""

    @classmethod
    def setUpClass(cls):
        cls.driver = webdriver.Firefox()

    @classmethod
    def tearDownClass(cls):
        cls.driver.quit()

    def test(self):
        # Place your testing here

    def teardown(self)
        # Put any additional cleanup here
```

You will need to send the driver to the correct page:
`self.driver.get('testurl')`

### Finding Elements
You can find elements using the `driver.find_element` method. It accepts the following arguments:
1. by: (use the By enum to choose how it searches the DOM e.g. By.CSS_SELECTOR, By.XPATH)
2. value: (The value that will be used to find the element)

XPATHs are direct paths that uniquely refer to an element on the page
CSS_SELECTORs can be CSS classes or ID fields (e.g. `.container`, `#title`)

### Working with elements
You can use the `WebElement.send_keys` method to send keys to any type of fields.
This accepts strings or enum values in the `Keys` enum. 

If you want to upload a file to a file upload field, you can use `WebElement.send_keys` with the path of the file intended to be uploaded. In general you will want to use the absolute path. Here is some code that you can use to obtain the path:
```python
test_image = os.path.abspath(
    os.path.join(os.path.dirname(__file__), "assets", "test_image.jpg")
)
```


### Waiting for page loads and redirect
The easy way to wait for a page to change is to use code like this:
```python
wait = WebDriverWait(self.driver, 10)
wait.until(lambda condition: <boolean condition>)
```

### Testing Values
Testing that values are what is expected is performed with assertions.
For example:
```python
assert 'Test Journal Alpha' in self.driver.page_source
assert 'John Doe III' in self.driver.page_source
assert 'Memo Field' in self.driver.page_source
assert 'Newlines Supported' in self.driver.page_source
assert 'defaults/journal_icon.svg' not in self.driver.page_source
```

If an assertion fails, the rest of the code should stop executing and allow you to see where it failed.
