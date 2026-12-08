# Ex08 CAMU Schedule using Bootstrap
## Date:8-12-2026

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
   <title>SLOT TIME TABLE</title>
   <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>
<h2 align="center">SLOT TIME TABLE-SHENO P (26004112)</h2> 
<table class="table">
<tr class="bg-primary">
    <td>Day/Time</td>
    <td>Monday</td>
    <td>Tuesday</td>
    <td>Wednesday</td>
    <td>Thursday</td>
    <td>Friday</td> 
    <td>Saturday</td>
</tr> 
<tr class="table-primary">
    <td>8:00-9:30</td>
    <td>CDS</td>
    <td>CMA</td>
    <td>FWAD</td>
    <td>CE</td>
    <td>Free Slot</td>
    <td>PP</td>
</tr>
<tr class="bg-warning">
    <td>9:45-11:15</td>
    <td>FWAT</td>
    <td  colspan="2" align="center">Free slot</td>
    <td>PP</td>
    <td>Free slot</td>
    <td></td>
</tr>
<tr class="bg-success">
    <td>11:45-1:00</td>
    <td colspan="6" align="center">Lunch</td>
</tr>
<tr class="table-danger">
    <td>1:15-2:45</td>
    <td>Free Slot</td>
    <td>FWAD</td>
    <td colspan="3" align="center">Free Slot</td>
    <td>CE</td>
</tr>
<tr class="bg-danger">
    <td>3:00-4:30</td>
    <td>DE</td>
    <td>Free slot</td>
    <td>PP</td>
    <td>DE</td>
    <td  colspan="2" align="center">Free slot</td>
</tr>
</table>
<br>
<table class="table">
<tr>
    <td>S.No.</td>
    <td>Subject Code</td>
    <td>Subject Name</td>
</tr>
<tr>
    <td>1.</td>
    <td>19AI414</td>
    <td>Fundamentals of Web Application Development(FWAD)</td>
</tr>
<tr>
    <td>2.</td>
    <td>19EY708</td>
    <td>Career Development skill(CDS)</td>
</tr>
<tr>
    <td>3.</td>
    <td>19EE404</td>
    <td>Digital Electronics(DE)</td>
</tr>
<tr>
    <td>4.</td>
    <td>19MA201</td>
    <td>Calculus and Matrix Algebra(CMA)</td>
</tr>
<tr>
    <td>5.</td>
    <td>19AI301</td>
    <td>Python Programming(PP)</td>
</tr>
<tr>
    <td>6.</td>
    <td>19EN101</td>
    <td>Communicative English(CE)</td>
</tr>
<tr>
    <td>7.</td>
    <td>19EE305</td>
    <td>Basic Electrical,Electronics and Measurement Engineering(BEEME)</td>
</tr>
</table>
</body>
</html>


```

## OUTPUT:
![alt text](<Screenshot (40).png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
