# Ex02 Django ORM Web Application
# Date:
# AIM
To develop a Django application to store and retrieve data from a bank loan database using Object Relational Mapping(ORM).

# DESIGN STEPS
## STEP 1:
Clone the problem from GitHub

## STEP 2:
Create a new app in Django project

## STEP 3:
Enter the code for admin.py and models.py

## STEP 4:
Execute Django admin and create details for 10 cars

# PROGRAM

admin.py

from django.contrib import admin
from .models import Employee,EmployeeAdmin
admin.site.register(Employee,EmployeeAdmin)

models.py

from django.db import models
from django.contrib import admin
class Employee (models.Model):
    eid=models.CharField(max_length=20,help_text="Employee ID")
    name=models.CharField(max_length=100)
    salary=models.IntegerField()
    age=models.IntegerField()
    email=models.EmailField()

class EmployeeAdmin(admin.ModelAdmin):
    list_display=('eid','name','salary','age','email')

# OUTPUT
<img width="1600" height="515" alt="SS1" src="https://github.com/user-attachments/assets/9ae84548-ad36-4899-bcf4-47e91097a0c4" />

<img width="1599" height="736" alt="SS 2" src="https://github.com/user-attachments/assets/6e5d2f66-493a-4d5c-84db-449d1513b46f" />


# RESULT
Thus the program for creating a database using ORM hass been executed successfully
