The field types in this section will be the ones used in GE03, as more are used going forward, they will be added

## Field Types
Charfield - This field is used when you want to limit the amount of text someone can enter. You use max_length = ### to do so
```
title = models.CharField(max_length = 200)
```