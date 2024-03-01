## Models and Relationships
- Update the `Student` model and create `Portfolio` and `Project` models with the required fields and relationships.

- To establish a one-to-one relationship between `Student` and `Portfolio`, add a `OneToOneField` in the `Student` class:
     ```
     class Student(models.Model):
          # previous fields
          portfolio = models.OneToOneField('Portfolio', on_delete=models.CASCADE, null=True, blank=True)
     ```
- A one-to-one relationship refers to a situation where one instance of a model is associated with exactly one instance of another model. This is useful for establishing a close, singular connection between two entities in a database schema. 

- To establish a one-to-many relationship between `Portfolio` and `Project`, add a `ForeignKey` in the `Project` class:
     ```
     class Project(models.Model):
          # previous fields
          portfolio = models.ForeignKey('Portfolio', on_delete=models.CASCADE)
     ``` 
- Ensure the order of classes in `models.py` is `Student`, `Portfolio`, and then `Project`.

- Define `__str__` and `get_absolute_url` methods for each model similar to how it is done for the `Student` model.

## Maintenance and Testing
- Test the functionality of the models and relationships in the Django admin panel. 

- Explore the relationships between models after migrating class updates. 

- Delete instances in the database via the Django admin panel if needed due to mistakes before migrating again.

## Reset Database (if needed)
- Read [Reset Database in Django](https://www.delftstack.com/howto/django/django-reset-database/) if you can't do the deletions above due to database issues.
- Depending on the data deleted, you may need to restart the server and create a new superuser.
- Read [Django One-To-Many Relationship](https://www.pythontutorial.net/django-tutorial/django-one-to-many/). If you come across the following when migrating you may need to do option 1 to fix the situation:
     ```
     It is impossible to add a non-nullable field 'portfolio' to a 
     student without specifying a default. This is because the database 
     needs something to populate existing rows.
     Please select a fix:
     1) Provide a one-off default now (will be set on all existing rows 
     with a null value for this column)
     2) Quit and manually define a default value in models.py.
     ```