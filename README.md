# Ex08 CAMU Schedule using Bootstrap
## Date:19.12.2026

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

~~~

<!DOCTYPE html>
<html>
<head>
    <title>CAMU Schedule</title>

    <!-- Bootstrap CDN -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
    rel="stylesheet">

    <style>
        body {
            background-color: #f2f6fc;
        }

        header {
            background-color: #0d6efd;
            color: white;
            text-align: center;
            padding: 20px;
        }

        footer {
            background-color: #212529;
            color: white;
            text-align: center;
            padding: 12px;
            margin-top: 30px;
        }

        th {
            background-color: #0d6efd !important;
            color: white !important;
        }
    </style>
</head>

<body>

    <!-- Header -->
    <header>
        <h1>CAMU - Class Schedule</h1>
        <p>Computer Science and Engineering</p>
    </header>

    <!-- Schedule Table -->
    <div class="container mt-5">

        <h2 class="text-center mb-4">Weekly Time Table</h2>

        <div class="table-responsive">
            <table class="table table-bordered table-striped table-hover text-center">

                <thead>
                    <tr>
                        <th>Day</th>
                        <th>9:00 - 10:00</th>
                        <th>10:00 - 11:00</th>
                        <th>11:15 - 12:15</th>
                        <th>12:15 - 1:00</th>
                        <th>2:00 - 3:00</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <td>Monday</td>
                        <td>Python</td>
                        <td>Mathematics</td>
                        <td>DBMS</td>
                        <td rowspan="5" class="table-warning">Lunch Break</td>
                        <td>English</td>
                    </tr>

                    <tr>
                        <td>Tuesday</td>
                        <td>Java</td>
                        <td>Physics</td>
                        <td>Python Lab</td>
                        <td>DBMS</td>
                    </tr>

                    <tr>
                        <td>Wednesday</td>
                        <td>Mathematics</td>
                        <td>English</td>
                        <td>Java</td>
                        <td>Web Design</td>
                    </tr>

                    <tr>
                        <td>Thursday</td>
                        <td>DBMS</td>
                        <td>Python</td>
                        <td>Physics</td>
                        <td>Mathematics</td>
                    </tr>

                    <tr>
                        <td>Friday</td>
                        <td>Web Design</td>
                        <td>Java</td>
                        <td>English</td>
                        <td>Python Lab</td>
                    </tr>
                </tbody>

            </table>
        </div>
    </div>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 CAMU Schedule. All Rights Reserved.</p>
    </footer>

</body>
</html>
~~~


## OUTPUT:



<img width="1565" height="740" alt="Screenshot 2026-12-19 183753" src="https://github.com/user-attachments/assets/196b7d5d-b39e-45e0-8ece-0a8182faa51c" />





## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
