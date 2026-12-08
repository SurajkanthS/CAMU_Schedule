# Ex08 CAMU Schedule using Bootstrap
## Date: 8-12-2026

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

<body bgcolor="">

    <center>
        

        <h2>SAVEETHA ENGINEERING COLLEGE</h2>
        <h3>SLOT TIME TABLE - S.SURAJKANTH(26014162)</h3>
    </center>

    <table class="table" >

        <tr class="bg-Success">
            <th>TIMINGS</th>
            <th>MONDAY</th>
            <th>TUESDAY</th>
            <th>WEDNESDAY</th>
            <th>THURSDAY</th>
            <th>FRIDAY</th>
            <th>SATURDAY</th>
        </tr>

        <tr >
            <th bgcolor="">8:00 AM - 9:29 AM</th>
            <td>PYT</td>
            <td>COMENG</td>
            <td>FWAD</td>
            <td>PYT</td>
            <td>PYT</td>
            <td>EMPD</td>
        </tr>

        <tr class="bg-primary">
            <th bgcolor="">9:45 AM - 11:15 AM</th>
            <td>FWAD</td>
            <td>COMENG</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>EMPD</td>
        </tr>

        <tr>
            <th bgcolor="">11:30 AM - 12:15 PM</th>
            <td>SCOFT-MM</td>
            <td>SCOFT-MM</td>
            <td>SCOFT-MM</td>
            <td>SCOFT-MM</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
        </tr>

        <tr class="bg-primary">
            <th bgcolor="">12:15 PM - 12:59 PM</th>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>SCOFT-MM</td>
            <td>FREE SLOT</td>
        </tr>

        <tr>
            <th bgcolor="">1:15 PM - 2:45 PM</th>
            <td>FREE SLOT</td>
            <td>FWAD</td>
            <td>FREE SLOT</td>
            <td>CDS</td>
            <td>FREE SLOT</td>
            <td>BEEE</td>
        </tr>

        <tr class="bg-primary">
            <th bgcolor="">3:00 PM - 4:30 PM</th>
            <td>CA</td>
            <td>FREE SLOT</td>
            <td>CA</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
        </tr>

    </table>

    <br>

    <center>
        <h2>SUBJECT DETAILS</h2>
    </center>

    <table class="table">

        <tr class="Success">
            <th>S.NO</th>
            <th>SUBJECT CODE</th>
            <th>SUBJECT NAME</th>
        </tr>

        <tr>
            <td>1</td>
            <td>19AI414</td>
            <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT (FWAD)</td>
        </tr>

        <tr class="bg-primary">
            <td>2</td>
            <td>19AI303</td>
            <td>ENGINEERING MECHANICS AND PRODUCT DEVELOPMENT(EMPD)</td>
        </tr>

        <tr>
            <td>3</td>
            <td>19AI301</td>
            <td>PYTHON PROGRAMMING (PYT)</td>
        </tr>

        <tr class="bg-primary">
            <td>4</td>
            <td>19EE305</td>
            <td>BASIC ELECTRICAL, ELECTRONICS AND MEASUREMENT ENGINEERING(BEEE)</td>
        </tr>

        <tr>
            <td>5</td>
            <td>19CS305</td>
            <td>COMPUTER ARCHITECTURE(CA)</td>
        </tr>

        <tr class="bg-primary">
            <td>6</td>
            <td>19EY708</td>
            <td>CAREER DEVELOPMENT SKILLS(CDS)</td>
        </tr>

        <tr>
            <td>7</td>
            <td>19EN101</td>
            <td>COMMUNICATIVE ENGLISH(COMENG)</td>
        </tr>

    </table>

</body>
</html>


```


## OUTPUT:

![alt text](image.png)



## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
