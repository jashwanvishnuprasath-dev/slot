# Ex03 Time Table
## Date:17/12/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
  <title>Slot Time Table</title>
  <style>
    body { font-family: "Times New Roman", serif; text-align: center; }
    /* Slot timetable */
    .slot { margin: 0 auto; border-collapse: collapse; width: 800px;
            border: 3px solid #555; }
    .slot th { background-color: gold; border: 1px solid #12c4d4;
               padding: 10px; font-size: 20px; }
    .slot td { background-color: #12c4d4; border: 1px solid gold;
               padding: 10px; font-size: 20px; }
    /* Subject table */
    .sub { margin: 30px auto; border-collapse: collapse; width: 800px;
           border: 2px solid #555; }
    .sub th, .sub td { border: 1px solid #999; padding: 8px; font-size: 20px; }
    .sub td.name { text-align: left; }
  </style>
</head>
<body>
  <!-- 1. College logo -->
  <img src="/static/logo.png" alt="College Logo" width="800">
  <!-- 2. Heading -->
  <h2>SLOT TIME TABLE - JASHWAN VISHNU PRASATH.V (26019132)</h2>
  <!-- 3. Slot timetable -->
  <table class="slot">
    <tr>
      <th>Day/Time</th>
      <th>Monday</th>
      <th>Tuesday</th>
      <th>Wednesday</th>
      <th>Thursday</th>
      <th>Friday</th>
    </tr>
    <tr>
      <th>8-10</th>
      <td colspan="3">FREE SLOT</td>
      <td>PHY</td>
      <td>CHE</td>
    </tr>
    <tr>
      <th>10-12</th>
      <td>GER</td>
      <td>FREE SLOT</td>
      <td>FWAD</td>
      <td>FWAD</td>
      <td>PHY</td>
    </tr>
    <tr>
      <th>12-1</th>
      <td colspan="5">L U N C H</td>
    </tr>
    <tr>
      <th>1-3</th>
      <td colspan="2">FREE SLOT</td>
      <td>MAT</td>
      <td>MAT</td>
      <td>SS</td>
    </tr>
    <tr>
      <th>3-5</th>
      <td colspan="2">FREE SLOT</td>
      <td>GER</td>
      <td>CHE</td>
      <td>FWAD</td>
    </tr>
  </table>
  <!-- 4. Subject table -->
  <table class="sub">
    <tr>
      <th>S. No.</th>
      <th>Subject Code</th>
      <th>Subject Name</th>
    </tr>
    <tr>
      <td>1.</td><td>19AI414</td>
      <td class="name">Fundamentals of Web Application Development (FWAD)</td>
    </tr>
    <tr>
      <td>2.</td><td>19EN612</td>
      <td class="name">German Basic (GER)</td>
    </tr>
    <tr>
      <td>3.</td><td>19PH206</td>
      <td class="name">Physics for Information Technology (PHY)</td>
    </tr>
    <tr>
      <td>4.</td><td>19CY205</td>
      <td class="name">Principles of Chemistry in Engineering (CHE)</td>
    </tr>
    <tr>
      <td>5.</td><td>19MA201</td>
      <td class="name">Calculus and Matrix Algebra (MAT)</td>
    </tr>
    <tr>
      <td>6.</td><td>19EY701</td>
      <td class="name">Soft Skills (SS)</td>
    </tr>
  </table>
</body>
</html>

```
## OUTPUT
![alt text](<Screenshot 2026-12-20 134257.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
