# Ex08 CAMU Schedule using Bootstrap
## Date:7.12.2026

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
        <title>SLOT TIMETABLE</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
       </head>
    <body >
        <center>
<h2>SLOT TIME TABLE - SINDHUJA S(26017254) </h2>
<br> <br>
<table class="table" table-striped >
    <tr class="bg-success">
        <th>DAY/TIME</th>
        <th>MONDAY</th>
        <th>TUESDAY</th>
        <th>WEDNESDAY</th>
        <th>THURSDAY</th>
        <th>FRIDAY</th>
        <th>SATURDAY</th>

    <tr class="bg-primary">
        <td>8 - 9:30</td>
        <td >CA</td>
        <td>MATH AI</td>
        <td >MATH AI</td>
        <td>PYTHON</td>
        <td >MATH AI</td>
        <td>PYTHON</td>
       
    </tr>
    <tr class="bg-warning">
        <td >9:45 - 11:15</td>
        <td>PYTHON</td>
        <td>FWAD</td>
        <td >FREE SLOT</td>
        <td >JAP</td>
        <td>FWAD</td>
        <td >CA</td>
    </tr>
    <tr class="bg-danger">
        <td >1:15 - 2:45</td>
        <td >FWAD</td>
        <td>BEEE</td>
        <td>FREE SLOT</td>
        <td>CDS</td>
        <td >FREE SLOT</td>
        <td>FREE SLOT</td>
    </tr>
    <tr class="bg-success">
        <td>3 - 4:30</td>
        <td>EDM</td>
        <td>EDM</td>
        <td>FREE SLOT</td>
        <td >JAP</td>
        <td>FREE SLOT</td>
        <td>JAP</td>
    </tr>



    
</table>
</center>
<br>
<center>
<table class="table">
    <tr class="bg-primary">
        <th> S.NO </th>
        <th>SUBJECT CODE</th>
        <th>SUBJECT NAME </th>
     </tr>
     <tr class="bg-danger">
        <td>1.</td>
        <td>19AI414</td>
        <td>Fundamentals of web application development(FWAD)</td>
     </tr>
     <tr class="bg-warning">
        <td>2.</td>
        <td>19AI301</td>
        <td>Python programming(PYTHON)</td>
        
     </tr>
     <tr class="bg-success">
        <td>3.</td>
        <td>19CS305</td>
        <td>Computer architecture(CA)</td>
     </tr>
     <tr class="bg-danger">
        <td>4.</td>
        <td>19GE624</td>
        <td>Japanese language N5 basic(JAP)</td>
     </tr>
     <tr class="bg-warning">
     <td>5.</td>
     <td>19AI302</td>
     <td>Engineering design and modelling(EDM)</td>
</tr>
<tr class="bg-success">
    <td>6.</td>
    <td>19MA220</td>
    <td>Mathematics for artificial intelligence(MATH AI)</td>
</tr>

<tr class="bg-danger">
    <td>7.</td>
    <td>19EY708</td>
    <td>Career development skill(CDS)</td>
</tr>
<tr class="bg-warning">
    <td>8.</td>
    <td>19EE305</td>
    <td>Basic electrical,electronics and measurement Engineering(BEEE)</td>
</tr>

</table>
</center>

    </body>
</html>

## OUTPUT:
<img width="1908" height="1007" alt="Screenshot 2026-12-07 232020" src="https://github.com/user-attachments/assets/67f1ffcc-4af4-4b30-a6c4-87e4f4fd7953" />



## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
