# Ex08 CAMU Schedule using Bootstrap
## Date:

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU Schedule</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-light">

    <nav class="navbar navbar-dark bg-primary">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">CAMU Schedule</a>
        </div>
    </nav>

    <div class="container mt-5">

        <h2 class="text-center text-primary mb-4">
            Class Timetable
        </h2>

        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover text-center align-middle">

                <thead class="table-primary">
                    <tr>
                        <th>Day</th>
                        <th>9:00 - 10:00</th>
                        <th>10:00 - 11:00</th>
                        <th>11:00 - 12:00</th>
                        <th>12:00 - 1:00</th>
                        <th>1:00 - 2:00</th>
                        <th>2:00 - 3:00</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <th>Monday</th>
                        <td>Python</td>
                        <td>Maths</td>
                        <td>English</td>
                        <td rowspan="6" class="table-warning fw-bold">Lunch</td>
                        <td>Physics</td>
                        <td>Lab</td>
                    </tr>

                    <tr>
                        <th>Tuesday</th>
                        <td>Maths</td>
                        <td>Python</td>
                        <td>Electronics</td>
                        <td>English</td>
                        <td>Lab</td>
                    </tr>

                    <tr>
                        <th>Wednesday</th>
                        <td>Physics</td>
                        <td>English</td>
                        <td>Python</td>
                        <td>Maths</td>
                        <td>Lab</td>
                    </tr>

                    <tr>
                        <th>Thursday</th>
                        <td>Python</td>
                        <td>Electronics</td>
                        <td>Maths</td>
                        <td>Physics</td>
                        <td>English</td>
                    </tr>

                    <tr>
                        <th>Friday</th>
                        <td>English</td>
                        <td>Python</td>
                        <td>Physics</td>
                        <td>Lab</td>
                        <td>Maths</td>
                    </tr>

                    <tr>
                        <th>Saturday</th>
                        <td>Maths</td>
                        <td>Physics</td>
                        <td>English</td>
                        <td>Python</td>
                        <td>Library</td>
                    </tr>
                </tbody>

            </table>
        </div>
    </div>

    <footer class="bg-primary text-white text-center p-3 mt-5">
        <p class="mb-0">© 2026 CAMU Schedule | Developed by Dhiya</p>
    </footer>

</body>
</html>


## OUTPUT:
![alt text](<schedule/templates/schedule/screenshots/Screenshot 2026-12-10 000140.png>)


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
