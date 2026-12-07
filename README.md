# Ex04 Time Table
# Date:
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
<html>
<head>
    <title>My Time Table</title>
    <style>
        body {
            background-color: rgb(241, 245, 249);
            text-align: center;
            color: rgb(35, 45, 60);
            margin: 5px;
        }
        .image {
            width: 350px;
            height: auto;
            display: block;
            margin: auto;
        }
        .heading {
            color: rgb(35, 65, 100);
            font-size: 25px;
            margin: 5px;
        }
        .subheading {
            color: rgb(35, 65, 100);
            font-size: 20px;
            margin: 5px;
        }
        .timetable {
            width: 100%;
            margin: auto;
            border-collapse: collapse;
            table-layout: fixed;
        }
        th, td {
            border: 1px solid rgb(82, 125, 168);
            padding: 4px;
            text-align: center;
            vertical-align: middle;
            color: rgb(35, 45, 60);
            height: 43px;
            box-sizing: border-box;
        }
        .time {
            background-color: rgb(45, 85, 130);
            color: white;
            font-size: 12px;
            font-weight: bold;
            height: 32px;
        }
        .weekdays {
            background-color: rgb(190, 220, 245);
            font-size: 11px;
            font-weight: bold;
        }
        .subject1 {
            background-color: rgb(210, 235, 215);
            font-size: 11px;
        }
        .subject2 {
            background-color: rgb(220, 235, 250);
            font-size: 11px;
        }
        .freeslot {
            background-color: rgb(255, 220, 230);
            font-size: 12px;
            font-weight: bold;
        }
        .lunch {
            background-color: rgb(250, 225, 205);
            writing-mode: vertical-rl;
            text-orientation: upright;
            letter-spacing: 1px;
            font-size: 13px;
            font-weight: bold;
            padding: 2px;
        }
        .mentormeet {
            background-color: rgb(250, 225, 205);
            writing-mode: vertical-rl;
            text-orientation: upright;
            letter-spacing: 1px;
            font-size: 13px;
            font-weight: bold;
            padding: 2px;
        }
        .details {
            background-color: rgb(165, 255, 184);
            color: white;
            font-size: 14px;
            font-weight: bold;
        }
        .subjectdetails {
            width: 75%;
            margin: 8px auto;
            border-collapse: collapse;
            table-layout: fixed;
        }
        .subjectdetails th,td {
            height: 27px;
            padding: 3px;
        }
        .color1, .color3, .color5, .color7 {
            background-color: rgb(210, 235, 215);
            font-size: 12px;
        }
        .color2, .color4, .color6, .color8 {
            background-color: rgb(220, 235, 250);
            font-size: 12px;
        }
        .subjectname {
            font-size: 12px;
        }
    </style>
</head>
<body>
    <img src="Saveetha Engineering College Autonomous Banner.png" class="image">
    <h1 class="heading">WEEKLY CLASS SCHEDULE</h1>
    <table class="timetable">
        <tr>
            <th class="time">DAY / TIME</th>
            <th class="time">8:00 - 9:30</th>
            <th class="time">9:45 - 11:15</th>
            <th class="time">11:30 - 12:15</th>
            <th class="time">12:15 - 1:00</th>
            <th class="time">1:15 - 2:45</th>
            <th class="time">3:00 - 4:45</th>
        </tr>
        <tr>
            <th class="weekdays">MONDAY</th>
            <td class="subject1">FUNDAMENTALS OF WEB APPLICATION</td>
            <td class="subject2">PYTHON PROGRAMMING</td>
            <td class="lunch" rowspan="6">LUNCH</td>
            <td class="mentormeet" rowspan="6">MENTOR MEET</td>
            <td class="subject1">JAPANESE LANGUAGE N5 BASIC</td>
            <td class="subject2">COMPUTER ARCHITECTURE</td>
        </tr>
        <tr>
            <th class="weekdays">TUESDAY</th>
            <td class="subject1">FUNDAMENTALS OF WEB APPLICATION</td>
            <td class="subject2">CALCULUS AND MATRIX ALGEBRA</td>
            <td class="subject1">DIGITAL ELECTRONICS</td>
            <td class="subject2">ENGINEERING DESIGN AND MODELING</td>
        </tr>
        <tr>
            <th class="weekdays">WEDNESDAY</th>
            <td class="freeslot">FREE SLOT</td>
            <td class="freeslot">FREE SLOT</td>
            <td class="freeslot">FREE SLOT</td>
            <td class="freeslot">FREE SLOT</td>
        </tr>
        <tr>
            <th class="weekdays">THURSDAY</th>
            <td class="subject1">PYTHON PROGRAMMING</td>
            <td class="subject2">JAPANESE LANGUAGE N5 BASIC</td>
            <td class="subject1">CAREER DEVELOPMENT SKILLS</td>
            <td class="subject2">COMPUTER ARCHITECTURE</td>
        </tr>
        <tr>
            <th class="weekdays">FRIDAY</th>
            <td class="subject1">DIGITAL ELECTRONICS</td>
            <td class="freeslot">FREE SLOT</td>
            <td class="freeslot">FREE SLOT</td>
            <td class="subject2">CALCULUS AND MATRIX ALGEBRA</td>
        </tr>
        <tr>
            <th class="weekdays">SATURDAY</th>
            <td class="subject1">PYTHON PROGRAMMING</td>
            <td class="freeslot">FREE SLOT</td>
            <td class="subject1">FUNDAMENTALS OF WEB APPLICATION</td>
            <td class="subject2">ENGINEERING DESIGN AND MODELING</td>
        </tr>
    </table>
    <h2 class="subheading">SUBJECT DETAILS</h2>
    <table class="subjectdetails">
        <tr class="details">
            <th>S.NO</th>
            <th>SUBJECT CODE</th>
            <th>SUBJECT NAME</th>
        </tr>
        <tr class="color1">
            <td>1</td>
            <td>19MA201</td>
            <td class="subjectname">CALCULUS AND MATRIX ALGEBRA</td>
        </tr>
        <tr class="color2">
            <td>2</td>
            <td>19AI301</td>
            <td class="subjectname">PYTHON PROGRAMMING</td>
        </tr>
        <tr class="color3">
            <td>3</td>
            <td>19AI414</td>
            <td class="subjectname">FUNDAMENTALS OF WEB APPLICATION</td>
        </tr>
        <tr class="color4">
            <td>4</td>
            <td>19CS305</td>
            <td class="subjectname">COMPUTER ARCHITECTURE</td>
        </tr>
        <tr class="color5">
            <td>5</td>
            <td>19AI302</td>
            <td class="subjectname">ENGINEERING DESIGN AND MODELING</td>
        </tr>
        <tr class="color6">
            <td>6</td>
            <td>19EY708</td>
            <td class="subjectname">CAREER DEVELOPMENT SKILLS</td>
        </tr>
        <tr class="color7">
            <td>7</td>
            <td>19GE624</td>
            <td class="subjectname">JAPANESE LANGUAGE N5 BASIC</td>
        </tr>
        <tr class="color8">
            <td>8</td>
            <td>19EE404</td>
            <td class="subjectname">DIGITAL ELECTRONICS</td>
        </tr>
    </table>
</body>
</html>

```
# OUTPUT

<img width="1920" height="1029" alt="WEB EXP-4" src="https://github.com/user-attachments/assets/57041fbc-212a-4c13-801e-36ddc0f2a398" />


# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
