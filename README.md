# Ex02 Django ORM Web Application
## Date: 

## AIM
To develop a Django Application to store and retrieve data from a Vehicle Service Database platform using Object Relational Mapping(ORM).

## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Detect changes and create migration files that describe how to modify the database schema

### STEP 5:
Execute the migration files and update the database schema to match your Django models

### STEP 6:
Create a superuser with full access rights to all models and data through the admin interface.

### STEP 7:
Apply the migration files of the created app to the database

### STEP 8:
Execute Django admin using localhost and create details for 10 entries

## PROGRAM
```
models.py
from django.db import models
from django.contrib import admin
class User(models.Model):
    Number = models.IntegerField(primary_key=True)
    Name = models.CharField(max_length=100)
    Email = models.EmailField()
    Address = models.TextField()
    City = models.CharField(max_length=50)
    Pincode = models.IntegerField()
    Password = models.CharField(max_length=100)

class UserAdmin(admin.ModelAdmin):
    list_display= ["Number","Name","Email","Address","City","Pincode","Password"]

admin.py
from django.contrib import admin
from .models import User,UserAdmin
admin.site.register(User,UserAdmin)
```



## OUTPUT
<img width="1052" height="582" alt="Screenshot 2026-12-09 174200" src="https://github.com/user-attachments/assets/dcb4aa1a-c2b0-47d3-bcb7-b14e44cdae92" />





## RESULT
Thus the program for creating vehicle service Database using ORM hss been executed successfully.
