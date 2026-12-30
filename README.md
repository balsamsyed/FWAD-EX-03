Ex 03 - CRUD Web Application Development Using Django

AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

DESIGN STEPS

Step 1: Create a Django project and an application.

Step 2:Define the Student model with the required fields (Name and Email).

Step 3:Run migrations to create the database table.

Step 4:Configure URL routing for Home, Add, Update, and Delete operations.

Step 5:Create the home() view to retrieve and display all student records.

Step 6:Create the add() view to insert a new student record into the database.

Step 7:Create the update() view to modify an existing student record using its ID.

Step 8:Create the delete() view to remove a student record using its ID.

Step 9:Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.

Step 10:Run the Django development server and perform all CRUD operations through the web browser.

PROGRAM
```

<!DOCTYPE html>
<html>
<head>
    <title>CRUD Application</title>
</head>
<body bgcolor="lightblue">

<center>
    <h1>STUDENT MANAGEMENT SYSTEM</h1>

    <form method="POST">
        {% csrf_token %}

        <input type="text" name="name"
               placeholder="Enter Student Name" required>

        <input type="text" name="dept"
               placeholder="Enter Department" required>

        <button type="submit" name="add">ADD</button>
    </form>

    <h2>Student Details</h2>

    <table border="1" cellpadding="10">
        <tr bgcolor="yellow">
            <th>ID</th>
            <th>Name</th>
            <th>Department</th>
            <th>Action</th>
        </tr>

        {% for student in students %}
        <tr>
            <td>{{ student.id }}</td>
            <td>{{ student.name }}</td>
            <td>{{ student.dept }}</td>
            <td>
                <a href="{% url 'edit' student.id %}">
                    Edit
                </a>

                <a href="{% url 'delete' student.id %}">
                    Delete
                </a>
            </td>
        </tr>
        {% endfor %}
    </table>

</center>
</body>
</html>
```

OUTPUT

<img width="1783" height="531" alt="Screenshot 2026-12-30 221026" src="https://github.com/user-attachments/assets/33a721a2-9c68-405c-b8cc-455113ce34b6" />


RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.

