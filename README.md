# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:07/10/2026
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM

# home.html
```
<!DOCTYPE html>
<html>
<head>
    <title>Student CRUD</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 30px; }
        table { border-collapse: collapse; margin-top: 20px; }
        th, td { border: 1px solid #999; padding: 8px; }
        form { display: inline; }
        input { padding: 5px; }
        button { padding: 5px 10px; cursor: pointer; }
    </style>
</head>
<body>
    <h1>Student Management</h1>

    <!-- ADD -->
    <h2>Add Student</h2>
    <form method="post" action="{% url 'add' %}">
        {% csrf_token %}
        <input type="text" name="name" placeholder="Name" required>
        <input type="email" name="email" placeholder="Email" required>
        <button type="submit">Add</button>
    </form>

    <!-- VIEW + UPDATE + DELETE -->
    <h2>All Students</h2>
    <table>
        <tr>
            <th>ID</th><th>Name</th><th>Email</th><th>Update</th><th>Delete</th>
        </tr>
        {% for s in students %}
        <tr>
            <td>{{ s.id }}</td>
            <td colspan="3">
                <form method="post" action="{% url 'update' s.id %}">
                    {% csrf_token %}
                    <input type="text" name="name" value="{{ s.name }}" required>
                    <input type="email" name="email" value="{{ s.email }}" required>
                    <button type="submit">Update</button>
                </form>
            </td>
            <td>
                <form method="post" action="{% url 'delete' s.id %}">
                    {% csrf_token %}
                    <button type="submit" onclick="return confirm('Delete this student?')">Delete</button>
                </form>
            </td>
        </tr>
        {% empty %}
        <tr><td colspan="5">No students yet.</td></tr>
        {% endfor %}
    </table>
</body>
</html>

```
# studentapp/models.py:
```
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()

    def __str__(self):
        return self.name
```

# studentproject/urls.py:
```
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('studentapp.urls')),
]

```

# studentapp/urls.py:
```
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('add/', views.add, name='add'),
    path('update/<int:id>/', views.update, name='update'),
    path('delete/<int:id>/', views.delete, name='delete'),
]

```
# studentapp/views.py:

```
from django.shortcuts import render, redirect, get_object_or_404
from .models import Student

def home(request):
    students = Student.objects.all()
    return render(request, 'home.html', {'students': students})

def add(request):
    if request.method == 'POST':
        Student.objects.create(
            name=request.POST['name'],
            email=request.POST['email'],
        )
    return redirect('home')

def update(request, id):
    student = get_object_or_404(Student, id=id)
    if request.method == 'POST':
        student.name = request.POST['name']
        student.email = request.POST['email']
        student.save()
    return redirect('home')

def delete(request, id):
    student = get_object_or_404(Student, id=id)
    if request.method == 'POST':
        student.delete()
    return redirect('home')
```

## OUTPUT

![alt text](image.png)

## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


