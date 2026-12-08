# Ex08 CAMU Schedule using Bootstrap
## Date:02/12/2026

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
        <title>Time Table</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>

        
    </head> 
      
    <body>
     <table class="table table-hover"  >
      <tr class="bg-primary">
            <td> Day/Time </td>
            <td> Monday </td>
            <td> Tuesday </td>
            <td> Wednesday </td>
            <td> Thursday </td>
            <td> Friday </td>
            <td> Saturday </td>
        </tr>

        <tr class="bg-danger">
            <td > 8:00-9:30 </td>
            <td> DE </td>
            <td> EDM </td>
            <td> FWAD </td>
            <td> Free slot </td>
            <td> math </td>
            <td> PS </td>
        </tr>
        
        <tr class="bg-warning">
            <td > 9:30-11:15 </td>
            <td> FWAD </td>
            <td> EDM </td>
            <td> Free slot </td>
            <td> math </td>
            <td> Free slot </td>
            <td> DE </td>
        </tr>

        <tr class="bg-info">
            <td > 11:30-12:15 </td>
            <td colspan="6" > Mentor Meet or Event </td>
        </tr>

         <tr class="bg-danger">
            <td > 12:15-01.15 </td>
            <td colspan="6" > Lunch Break </td>
        </tr>

        <tr class="bg-warning" >
            <td > 01.15-02.44 </td>
            <td> Free Slot </td>
            <td> FWAD </td>
            <td> Free Slot </td>
            <td> PS </td>
            <td colspan="2" > Free slot </td>
        </tr>

        <tr class="bg-info">
            <td > 03:00-04:30 </td>
            <td colspan="2" > Free Slot </td>
            <td> PP </td>
            <td> Free slot </td>
            <td> PP </td>
            <td> PP </td>
        </tr>

     </table><br><br>
     <table class="table table-borded table-hover"  border="1" cellspacing="2" cellpading="12">
      <caption  style="font-family:'Times New Roman', Times, serif; font: size 45px;"><b>SLOT TIME TABLE - Sherin liya J.E[26019443]</b></caption>

     <tr class ="bg-primary">
        <td> S.No </td>
        <td> Subject Code </td>
        <td> Subject Name </td>
     </tr>
     <tr class ="bg-success">
        <td> 1. </td>
        <td> 19AI414 </td>
        <td> Fundamentals of Web Application Development(FWAD) </td>
     </tr>
     <tr class ="bg-success" >
        <td> 2. </td>
        <td> 19AI301 </td>
        <td> Python Programming(Python) </td>
     </tr>   
     <tr class ="bg-success" >
        <td> 3. </td>
        <td> 19AI302 </td>
        <td> Engineering Design And Modelling(EDM) </td>
     </tr>   
     <tr class ="bg-success" >
        <td> 4. </td>
        <td> 19EE404 </td>
        <td> Digital Electronics</td>
     </tr>   
     <tr class ="bg-success" >
        <td> 5. </td>
        <td> 19EN105 </td>
        <td> Public Speaking</td>
     </tr>   
     <tr class ="bg-success">
        <td> 6. </td>
        <td> 19MA211 </td>
        <td> Statics Numericals and Methods </td>
     </tr>
     
     </table>
    </body>
</html>
```
## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
