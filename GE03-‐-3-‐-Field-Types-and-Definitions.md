The field types in this section will be the ones used in GE03, as more are used going forward, they will be added

## Field Options
Null - sets empty values in the database to Null. To do this set null = True in the options

Blank - makes a value optional, default value is false. Make it optional by doing blank = true

Unique - if set to true, this value must unique through the table. Important for OneToOneFields

## Field Types
CharField(max_length, **options) - This field is used when you want to limit the amount of text someone can enter
```
title = models.CharField(max_length = 200)
```

BooleanField(**options) - This field is used for true/false and is represented by a checkbox. Its default value is false
```
is_active = models.BooleanField()
```

TextField(**options) - This field is like a CharField, but it has no limit to what can be typed
```
about = models.TextField()
```

## Relationship Fields
ForeignKey - This is used for the many to one relationship. 