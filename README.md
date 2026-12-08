# Ex08 CAMU Schedule using Bootstrap
## Date:08/12/2026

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
```
<html>
<head>
        <title>Slot Time Table</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
        <body>
            
            <h1 align="center">Slot Time Table - LOHITH KRISHNA S(26007644)</h1>
            <table class="table table-hover table-bordered" >
                
                <tr align="center" class="bg-info">
                    <th>Day/Time</th>
                    <th>Monday</th>
                    <th>Tuesday</th>
                    <th>Wedneesday</th>
                    <th>Thursday</th>
                    <th>Friday</th>
                    <th>Saturday</th>
                </tr>
                <tr align="center" class="bg-danger" >
                    <th >8:00-9:30</th>
                    <td>FWAD</td>
                    <td>FREE SLOT</td>
                    <td>MAT</td>
                    <td>FWAD</td>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                    
                </tr>
                <tr class="bg-primary">
                    <th >9:30-9:45</th>
                    <td align="center" colspan="6">BREAK TIME</td>
                </tr>
                <tr align="center" class="bg-success">
                    <th >9:45-11:15</th>
                    <td>CA</td>
                    <td>PY</td>
                    <td>FREE SLOT</td>
                    <td>PY</td>
                    <td>PY</td>
                    <td>BEEE</td>
                </tr>
                <tr class="bg-primary">
                    <th >11:15-11:30</th>
                    <td align="center" colspan="6">BREAK TIME</td>
                </tr>
                <tr align="center" class="bg-warning">
                    <th>11:30-12:15</th>
        
                    <td align="center" colspan="6">LUNCH</td>
                </tr>
                <tr align="center" class="bg-danger">
                    <th >12:15-1:00</th>
                    
                    <td align="center" colspan="6">MENTOR MEET</td>
                </tr>
                <tr class="bg-primary">
                    <th >1:00-1:15</th>
                    <td align="center" colspan="6">BREAK TIME</td>
                </tr>
                <tr align="center" class="bg-success">
                    <th >1:15-2:45</th>
                    <td>FREE SLOT</td>
                    <td>MAT</td>
                    <td>FREE SLOT</td>
                    <td>JAP</td>
                    <td>JAP</td>
                    <td>CDS</td>
                    
                </tr>
                <tr class="bg-primary">
                    <th >2:45-3:00</th>
                    <td align="center" colspan="6">BREAK TIME</td>
                </tr>
                <tr align="center" class="bg-success">
                    <th >3:00-4:30</th>
                    <td>FREE SLOT</td>
                    <td>FWAD</td>
                    <td>CA</td>
                    <td>FREE SLOT</td>
                    
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                    
                    
                </tr>
            </table>
            
        </body>        
</html>
```

## OUTPUT:

<img width="1920" height="1080" alt="Screenshot 2026-12-08 111823" src="https://github.com/user-attachments/assets/a6945ea6-fc83-4e69-be08-3913e41ecbca" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
