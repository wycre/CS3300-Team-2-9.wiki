## Unit Tests
Unit tests are used to test the individual parts of a Django app. They are important to know if everything is working as it is supposed individually. this helps to pinpoint any problems you may encounter. Generally, unit tests go in the tests.py file of your app.

### TestCase
This is the most important import when it comes to testing
```
from django.test import TestCase
```
TestCase is responsible for creating a new database when running unit tests. This ensures the things you already have created won't be affected by the testing.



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


## Role-Based Permissions
Django's built-in authentication system allows/disallows users from accessing resources or executing actions depending on the permissions associated with the role assigned to the users.

### Creating Models for Roles and Permissions
- Defining the _Module_ model:
```python
class Module(models.Model):
    name = models.CharField(max_length=200)
```
- Creating the _Permission_ model:
```python
class Permission(models.Model):
    name = models.CharField(max_length=200)
    module = models.ForeignKey(Module, on_delete=models.CASCADE)
```
- Designing the _Role_ model:
```python
class Role(models.Model):
    name = models.CharField(max_length=200)
    permissions = models.ManyToManyField(Permission)
```
- Linking roles and permissions using the _UserRole_ model:
```python
class UserRole(models.Model):
    user = models.OneToOneFiled(User, on_delete=models.CASCADE)
    role = models.ForeignKey(Role, on_delete=models.SET_NULL, null=True)
```
### Defining Custom Decorators for Permissions
- Understanding the role of decorators

In Python, decorators are a powerful feature that allow us to modify the behavior of functions or methods. Apart from using for permission checking for role-based access control, they are commonly used in Django to add functionality to view functions, such as authentication, caching.
- Creating the _has_permission_ decorator:
```python
from functools import wraps
from django.http import HttpResponseForbidden
from .models import *

def get_user_role(user):
    user_role= UserRole.objects.get(user__id = self.id)
    return user_role.role

def has_permission(perm_name):
    def decorator(view_func):
        @wraps(view_func)
        def _wrapped_view(request, *args, **kwargs):
            if request.user.is_authenticated:
                user_role = get_user_role(request.user)
                if user_role and user_role.permissions.filter(name=perm_name).exists():
                    return view_func(request, *args, **kwargs)
            return HttpResponseForbidden("You don't have permission to access this page.")
        return _wrapped_view
    return decorator
```
- Apply the decorator to our view functions:
```python
# other imports
from .decorators import has_permission

@has_permission('retrive_job')
def job_list(request):
    # ...
    pass

@has_permission('update_project')
def project_edit(request):
    # ...
    pass
```
### Managing User Roles and Assigning Roles
Using the django shell, let's create a user, role, and a user role:
```python
user = User.objects.get(username='username')
role = Role.objects.get(name='role_name')
user_role = UserRole.objects.create(user=user, role=role)
```
### Creating Modules, Roles, and Permissions
We can use the django shell to create objects and link them together just to see if it works or not. Adding new modules and defining custom roles with specific permissions should be easy. Remember that each module, permission, and role adds a layer of fun and control.
```python
# Create new modules
job_module= Module.objects.create(name="Job Management")
project_module= Module.objects.create(name="Project Management")

# Create permissions and associate them with modules like this
Permission.objects.create(
    name="create_job",
    module=job_module,
)
Permission.objects.create(
    name="retrive_job",
    module=job_module,
)
Permission.objects.create(
    name="update_job",
    module=job_module,
)
Permission.objects.create(
    name="delete_job",
    module=job_module,
)
Permission.objects.create(
    name="create_project",
    module=project_module,
)
Permission.objects.create(
    name="retrive_project",
    module=project_module,
)
...

# Define custom roles
role_admin = Role.objects.create(name="Admin")
role_emp = Role.objects.create(name="Employee")

# Get permissions (Note: replace these IDs with actual permission IDs)
perm_admin = Permission.objects.filter(id__in=[1, 2, 3, 4, 5, 6]) # all permissions
perm_emp = Permission.objects.filter(id__in=[2, 6]) # only read permissions

# Assign permissions to roles
role_admin.permissions.set(perm_admin)
role_emp.permissions.set(perm_emp)
```
- Creating HTML Templates:

You also need to create appropriate HTML templates for the forms, success messages, and selection of permissions for defining custom roles.