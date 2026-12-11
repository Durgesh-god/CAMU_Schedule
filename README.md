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
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>CAMU Schedule</title>
         <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"rel="stylesheet">
    </head>
    <body>

    <nav class="navbar navbar-dark bg-primary">
        <div class="container-fluid">
            <a class="navbar-brand" href="#">CAMU Schedule</a>
        </div>
    </nav>

    <div class="container-fluid mt-3">

        <h2>Durgesh D</h2>

        <div class="table-responsive">
            <table class="table table-bordered table-striped table-primary">
                <thead>
                    <tr>
                        <th>Time and Days</th>
                        <th>8:00-9:30</th>
                        <th>9:45-11:14</th>
                        <th>12:15-1:00</th>
                        <th>1:15-2:45</th>
                        <th>3:00-4:30</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <th>Monday</th>
                        <td>Engineering designing and modeling</td>
                        <td>EMPD</td>
                        <td>Mentor Meet</td>
                        <td>-</td>
                        <td>-</td>
                    </tr>
                    <tr>
                        <th>Tuesday</th>
                        <td>EMPD</td>
                        <td>Calculus And Matrix</td>
                        <td>Mentor Meet</td>
                        <td>Web Application</td>
                        <td>-</td>
                    </tr>
                    <tr>
                        <th>Wednesday</th>
                        <td>Engineering design and Model</td>
                        <td>-</td>
                        <td>Mentor Meet</td>
                        <td>-</td>
                        <td>Fundamentals of Web Development</td>
                    </tr>
                    <tr>
                        <th>Thursday</th>
                        <td>Calculus And Matrix</td>
                        <td>python</td>
                        <td>Mentor Meet</td>
                        <td>Fundamentals of Web Development</td>
                        <td>-</td>
                    </tr>
                    <tr>
                        <th>Friday</th>
                        <td>Cyber law and compliances</td>
                        <td>-</td>
                        <td>Mentor Meet</td>
                        <td>-</td>
                        <td>-</td>
                    </tr>
                    <tr>
                        <th>Saturday</th>
                        <td>python</td>
                        <td>Cyber law and compliances</td>
                        <td>Mentor Meet</td>
                        <td>Calculus And Matrix</td>
                        <td>-</td>
                    </tr>
                </tbody>
            </table>
        </div>
    
    </div>

    <footer class="bg-primary text-white text-center p-3">
        Created by Durgesh D
    </footer>

    </body>
    </html>
## OUTPUT:

<img width="1905" height="642" alt="Screenshot 2026-12-10 144819" src="https://github.com/user-attachments/assets/0b9b37d2-0cd6-44dd-b55c-fec8ba7b8566" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
