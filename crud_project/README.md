# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:4.12.2026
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
from django.shortcuts import render, redirect, get_object_or_404
from .models import Student

# Display all students
def home(request):
    students = Student.objects.all()
    return render(request, 'studentapp/home.html', {'students': students})


# Add a new student
def add(request):
    if request.method == 'POST':
        name = request.POST['name']
        email = request.POST['email']

        Student.objects.create(name=name, email=email)

        return redirect('home')

    return redirect('home')


# Update student details
def update(request, id):
    student = get_object_or_404(Student, id=id)

    if request.method == 'POST':
        student.name = request.POST['name']
        student.email = request.POST['email']
        student.save()

        return redirect('home')

    return redirect('home')


# Delete student
def delete(request, id):
    student = get_object_or_404(Student, id=id)

    if request.method == 'POST':
        student.delete()

    return redirect('home')



## OUTPUT
![Output](https://raw.githubusercontent.com/jeevikajaswanthi/CURD/main/Screenshot%202026-12-04%20092120.png)



## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


