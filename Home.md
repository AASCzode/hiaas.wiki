PRACTICAL-01
a). Document Structure Tags
PROGRAM:
   <!DOCTYPE html>
    <html lang="en">
        <head>
            <meta charset="utf-8">
            <title>Muqsit</title>
        </head>
        <body>
            <h1>Heading Tag</h1>
            <p>Paragraph Tag</p>
            
        </body>

    </html>



OUTPUT:

 


b). Various Text Formatting Tags
PROGRAM:
<!DOCTYPE html>

    <html lang="en">
        <head>
            <meta charset="utf-8">
            <title>Huzaifa</title>
        </head>
        <body>
            <p>Normal Text</p>
            <p><b>Bold text</b></p>
            <p><strong>StrongText</Strong></strong></p>
            <p><i>Italic Tag</i></p>
            <p><Em>Emphasized Text</Em></p>
        </body>

    </html>

OUTPUT:
 
 
c). List Tags
PROGRAM:

<!DOCTYPE html>

<html lang="en">

<head>
    <meta charset="utf-8">
    <title>Huzaifa The Model</title>
</head>

<body>
    <ul>
        <li>Nashra</li>
        <li>Muqsit</li>
    </ul>

    <ol>
        <li>Teacher</li>
        <li>Self Enthusiast</li>
    </ol>
</body>

</html>

OUTPUT:
 

d). Image and Image Maps
PROGRAM:
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Image map</title>
</head>
<body>
    <img src="Images/main.jpg" alt="error" usemap="#muq">
    <map name="muq">
        <area shape="rect" coords="28,34,159,165" href="Images/first.jpg" target="_blank">
        <area shape="rect" coords="561,87,738,250" href="Images/second.jpg" target="_blank">
        <area shape="rect" coords="62,377,252,502" href="Images/third.jpg" target="_blank">
    </map>
</body>
</html>

OUTPUT:
 




First Click on Image Coordinates:
 











Second Click on Image Coordinates:

 


Third Click on Image Coordinates:
 
PRACTICAL-02

a). Table tags
PROGRAM:
<html>
<head>
    <title>Hello Jujutsu Kaisen Gang</title>
</head>
<body>
    <table bgcolor="blue" border="1" width="400" height="400">
        <tr>
            <th>Name</th>
            <th>Roll No</th>
        </tr>
                  <tr>
            <td> Muqsit </td>
            <td> 73 </td>
  </tr>
    </table>
</body>
</html>

OUTPUT:
 

b). Form Tags(forms with various form elements)
PROGRAM:
<html>

<head>
    <style>
        .halal {
            height: 20px;
            width: 20px;
        }
    </style>
</head>

<body>
    <br>
    <h1>Student Admission form</h1>
    <form method="get" action="https://www.google.com/">
        <h2>Admission date</h2>
        <input type="date">Date
        <br>
        <h3>Enter your Detail</h3>
        <input type="text" placeholder="First Name">
        <br>
        <input type="text" placeholder="Middle Name">
        <br>
        <input type="text" placeholder="last Name">
        <br>
        <input type="number" placeholder="Roll No">
        <br>
        <input type="number" placeholder="Contact No">
        <br>
        <input type="email" placeholder="Email">
        <br>
        <input type="password" placeholder="Password">
        <br>
        <h4>Gender</h4>
        <input type="radio" name="g">Male
        <br>
        <input type="radio" name="g">Female
        <br>
        <h5>Date of Birth</h5>
        <input type="date">DD/MM/YYYY
        <br>
        <h6>Select your class</h6>
        <input type="radio" name="sub">FYCS
        <input type="radio" name="sub">SYCS
        <input type="radio" name="sub">FYIT
        <input type="radio" name="sub">SYIT
        <br>
        <h7>Select your subject</h7>
        <input type="checkbox" value="maths">maths
        <br>
        <input type="checkbox" value="sci">liner algebra
        <br>
        <input type="checkbox" value="sci">Python
        <br>
        <input type="checkbox" value="sci">html
        <br>
        <input type="checkbox" value="sci">c++
        <br>
        <h8>Enter your current Address</h8>
        <input type="textarea" value="Address">
        <br>
        <h9>Select your city</h9>
        <select name="city">
            <option>--none--</option>
            <option>Mumbai</option>
            <option>Thane</option>
            <option>Maharashtra</option>
            <option>Kalyan</option>
            <br>
            <input type="submit" placeholder="submit">
        <p>
            <a href="https://google.com">
               <img src="Images/search.png" class="halal" alt="Unexpected error" />
            </a>
        </p>
    </form>

</body>

</html>









OUTPUT:

 
 

on Click on Submit/Search image:
 











c). Navigation across multiple pages 
PROGRAM: (main page)
<html>
<head>
    <title>Headache</title>
</head>
<body style="background-color:#1c87c9;text-align: center;">
    <h1>
        Web Page Navigation
    </h1>
    <div text-align="center">
        Welcome to home page.<br>
        This is sample of Web page navigation
    </div>
    <!-- web.html File PROGRAMS: -->
    <div>
        <h2>Test Page 1</h2>
        <a href="test1.html">Test Page 1</a>
        <p>my first paragraph</p>
    </div>
    <!-- Test.html File -->
    <div>
        <h2>Test Page 2</h2>
        <a href="test2.html">Test Page 2</a>
        <p>My second paragraph</p>
    </div>
</body>
</html>

PROGRAM: (navigation page 1)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Test Page 1 </title>
</head>
<body>
    <h1>Test Page 1</h1>
    <p>Lorem ipsum, dolor sit amet consectetur adipisicing elit. Laudantium, eveniet.</p>
</body>
</html>


PROGRAM: (navigation page 2)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Test Page 2 </title>
</head>
<body>
    <h1>Test Page 2</h1>
    <p>Lorem ipsum, dolor sit amet consectetur adipisicing elit. Laudantium, eveniet.</p>
</body>
</html>

OUTPUT: (main page)
 



OUTPUT: (navigation page 1)
 

OUTPUT: (navigation page 2)
 
d). Embedded Multimedia elements
PROGRAM:
<html>
<head>
    <title>Muqsit</title>
    <h1 style="color: rgb(0, 102, 255);">Multimedia Demo</h1>
</head>
<body>
    <div>
        <h2 style="color: rgb(38, 255, 0);">
            Video play
        </h2>
        <video width="200" controls>
            <source src="videos/messi.mp4" type="video/mp4">
        </video>
    </div>
    <div>
        <h2 style="color: rgb(195, 0, 255);">
            Audio play
        </h2>
        <audio width="300" controls>
            <source src="audio/Alan Walker - Faded.mp3" type="audio/mp3">
        </audio>
    </div>
</body>
</html>













OUTPUT:

 




PRACTICAL-03
a). CSS properties to change the background of a Page
b). CSS properties to change Fonts and Text Style
c). CSS properties for positioning an element
PROGRAM:
<html lang="en">
<head>
    <title>Css Properties </title>
    <style>
        body {
            background-color: aqua;
        }
        p {
            background-color: black;
            font-size: 100px;
            text-align: center;
            color: red;
            font-family: 'Times New Roman', Times, serif;
        }
        h1 {
            background-color: rgb(229, 192, 255);
            color: rgb(0, 128, 58);
            margin: 100px;
            text-align: center;
        }
    </style>
</head>
    <body>
        <h1>Huzaifa the model</h1>
        <p><b><i><u> Hey Model </u></i></b></p>
    </body>
</html>







OUTPUT:
 




















PRACTICAL-04
a) i).  Fibonacci
PROGRAM:
<html>
<head>
    <title> Fibonacci Series in JavaScript </title>
</head>
<body>
    <script>
        // declaration of the variables  
        var n1 = 0, n2 = 1, next_num, i;
        var num = parseInt(prompt(" Enter the limit for Fibonacci Series "));
        document.write("Fibonacci Series: ");
        for (i = 1; i <= num; i++) {
            document.write(" <br> " + n1);
            next_num = n1 + n2;
            n1 = n2;
            n2 = next_num;
        }
    </script>
</body>
</html>

OUTPUT:
 

ii). Factorial
PROGRAM:
<html>
<head>
    <title>Factorial of a number</title>
</head>
<body style="background-color: red;" onLoad=fact()>
    <script language="javascript">
        function fact() {
            fact = 1;
            a = prompt("Enter a number");
            for (i = 1; i <= a; i++) {
                fact = fact * i;
            }
            alert("The factorial of " + a + " is " + fact);
        }
    </script>
</body>
</html>

OUTPUT:
 








iii). Prime Numbers
PROGRAM:
<!doctype html>
<html>
<body>
    <script>
        var num, i, chk = 0;
        num = 130;
        for (i = 2; i < num; i++) {
            if (num % 2 == 0) {
                chk++;
                break;
            }
        }
        if (chk == 0)
            document.write(num + " is a Prime Number");
        else
            document.write(num + " is not a Prime Number");
    </script>
</body>
</html>

OUTPUT:
 







iv). Expressions:
PROGRAM:
<html>
<head>
    <title>Expression</title>
</head>
<body onLoad="Expression()">
    <script language="javascript">
        function Expression() {
            x = prompt("Enter the first number");
            y = prompt("Enter the second number");
            op = prompt("Enter the operation to be performed");
            if (op == "+") {
                a = parseInt(x);
                b = parseInt(y);
                z = a + b;
            }
            if (op == "-") {
                z = x - y;
            }
            if (op == "*") {
                z = x * y;
            }
            if (op == "/") {
                z = x / y;
            }
            document.write("The answer is " + z);
        }
    </script>
</body>
</html>






OUTPUT:
 

v) i). Reverse of a Number:
PROGRAM:
<!DOCTYPE html>
<html lang="en">
<head>
    <title>reverse of a number</title>
</head>
<body>
    <script>
        let number = prompt("Enter the number to reverse");
        let reverse = Array.from(number).reverse();
        reverse.forEach((item) => {
            document.write(`${item} <br>`);
        })
    </script>
</body>
</html>

OUTPUT:
 
  
ii). Reverse of a String:
PROGRAM:
<!DOCTYPE html>
<html lang="en">
<head>
    <title>reverse of string</title>
</head>
<body>
    <script>
        let string = prompt("Enter the string 2 reverse..")
        let reverse = Array.from(string).reverse();
        reverse.forEach((element) => {
            document.write(element)
        })
    </script>
</body>
</html>

OUTPUT:
 
  
b). Validation 
PROGRAM:
<!DOCTYPE html>
<html lang="en">
<head>
    <title>reverse of string</title>
</head>
<body>
    <script>
        let string = prompt("Enter the string 2 reverse..")
        let reverse = Array.from(string).reverse();
        reverse.forEach((element) => {
            document.write(element)
        })
    </script>
</body>
</html>

OUTPUT:
 
PRACTICAL-05
a). Demonstrating different JavaScript Objects such as String, RegExp, Math, Date.
PROGRAM: (String-object)
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Document</title>
</head>
<body>
    <h2>JavaScript String-object</h2>
    <script>
        var str = "JavaScript-Stringobject";
        document.write(str); 
    </script> 
</body>
</html>

OUTPUT:
 








PROGRAM: (RegExp-object)
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Document</title>
</head>
<body>
    <h2>JavaScript RegEx-object</h2>
    <p id="searchOperation"></p>
    <script>
        let text = "JavaScript Regular Expression (Search-Operation)";
        document.write(text); 
        let n = text.search(/Regular Expression/i);
        document.getElementById("searchOperation").innerHTML = n
    </script> 
</body>
</html>

OUTPUT:
 









PROGRAM: (Math-object) 
<!DOCTYPE html>
<html lang="en">
<body>
    <h2>JavaScript Math-object</h2>
    There are different kinds of math object such as <strong>Constant()</strong>
    <strong> Round()</strong><strong> Min()</strong><strong> Max()</strong><strong> Ceil()</strong>
    <strong> Floor()</strong><strong> Trunc()</strong><strong> Sign()</strong><strong> pown()</strong>
    <strong> sqrt()</strong><strong> abs()</strong><strong>sin()/cos()</strong>
    <strong> log()</strong><strong> random()</strong> etc......
    <p id="Math-object"></p>
    <script>
        document.getElementById("Math-object").innerHTML = "<p><b> 0.Math.E:</b> " + Math.E + "</p>" +
            "<p><b> 1.round():</b> " + Math.round(4.6) + "</p>" +
            "<p><b> 2.ceil():</b> " + Math.ceil(-4.9) + "</p>" +
            "<p><b> 3.floor() :</b> " + Math.floor(4.9) + "</p>" +
            "<p><b> 4.trunc() :</b> " + Math.trunc(4.3) + "</p>" +
            "<p><b> 5.sign() :</b> " + Math.sign(-4) + "</p>" +
            "<p><b> 6.pow() :</b> " + Math.pow(8, 2) + "</p>" +
            "<p><b> 7.sqrt :</b> " + Math.sqrt(64) + "</p>" +
            "<p><b> 8.abs :</b> " + Math.abs(-4.3) + "</p>" +
            "<p><b> 9.sin():</b> " + Math.sin(90) + "</p>" +
            "<p><b> 10.min:</b> " + Math.min(0, 54, 1, 25, 24, 60) + "</p>" +
            "<p><b> 11.max():</b> " + Math.max(25, 50, 100, 75, 5) + "</p>" +
            "<p><b> 12.log():</b> " + Math.log(2.5) + "</p>" +
            "<p><b> 13.random:</b> " + Math.random() + "</p>"
    </script>
</body>
</html>









OUTPUT: 
 














PROGRAM: (Date-object)
<!DOCTYPE html>
<html lang="en">
<body>
    <h2>JavaScript Date-object</h2>
<p id="Date"></p>
<p id="Hour"></p>
<p id="Month"></p>
<p id="Year"></p>
<p id="now"></p>
<script>
    const d = new Date();
    document.getElementById("Date").innerHTML=
    "<p><b> getDate() method returns the day of a date as a number (1-31):</b> " +  d.getDate(); + "</p>"
    document.getElementById("Month").innerHTML=
    "<p><b> getMonth() method returns the month of a date as a number (0-11):</b> " +  d.getMonth(); + "</p>"
    document.getElementById("Hour").innerHTML=
    "<p><b> getHours() method returns the hours of a date as a number (0-23):</b> " +  d.getHours(); + "</p>"
    document.getElementById("Year").innerHTML=
    "<p><b> getFullYear() method returns the year of a date as a four digit number:</b> " +  d.getFullYear(); + "</p>"
    </script>
</body>
</html>









OUTPUT:
 
b). Demonstrating different JavaScript Objects such as Window, Navigator, History, Location, Document.
PROGRAM: (Window-object)  
<!DOCTYPE html>
<html lang="en">
<body>
    <h2>JavaScript Windows-Object </h2>
    <p> there are various type of method of Windows-Object in JavaScript
        <strong>alert()</strong>
        <strong>confirm()</strong>
        <strong>prompt()</strong>
        <strong>open()</strong> respectively.... and so on
    </p>
    <script type="text/javascript">
        function m() {
            alert("Hello This is Alert Box");
        }  
    </script>
    <input type="button" value="Click" onclick="m()" /> alert()
    <br><br>
    <script type="text/javascript">
        function ms() {
            var v = confirm("Are u sure?");
            if (v == true) {
                alert("ok");
            }
            else {
                alert("cancel");
            }
        }  
    </script>
    <input type="button" value="delete record" onclick="ms()" /> confirm()
    <br><br>
    <script type="text/javascript">
        function msg() {
            var v = prompt("Who are you?");
            alert("I am " + v);
        }  
    </script>
    <input type="button" value="click" onclick="msg()" /> prompt()
    <br><br>
    <script type="text/javascript">
        function msgg() {
            open("http://www.javatpoint.com");
        }  
    </script>
    <input type="button" value="javatpoint" onclick="msgg()" />
</body>
</html>

OUTPUT:
 





PROGRAM: (Navigator-object)
<!DOCTYPE html>
<html lang="en">
<body>
    <h2>JavaScript Navigator-Object </h2>
    <p>There are numours types of <i>Navigator object in JavaScript</i> such as
        <strong>aapCodeName</strong>
        <strong>aapName</strong>
        <strong>platform</strong>
        <strong>product</strong> Etc.......
    </p>
    <script>
        document.writeln("<br/>navigator.appCodeName: " + navigator.appCodeName);
        document.writeln("<br/>navigator.appName: " + navigator.appName);
        document.writeln("<br/>navigator.appVersion: " + navigator.appVersion);
        document.writeln("<br/>navigator.cookieEnabled: " + navigator.cookieEnabled);
        document.writeln("<br/>navigator.language: " + navigator.language);
        document.writeln("<br/>navigator.userAgent: " + navigator.userAgent);
        document.writeln("<br/>navigator.platform: " + navigator.platform);
        document.writeln("<br/>navigator.onLine: " + navigator.onLine);
        document.writeln("<br/>navigator.product: " + navigator.product); 
    </script>
</body>
</html>
OUTPUT:
 




PROGRAM: (History-object)
<!DOCTYPE html>
<html lang="en">
<body>
    <h2>JavaScript History-Object </h2>
    <p>
        The list of history Object is follows :<br>
        <strong>back()</strong><br>
        <strong>forward()</strong><br>
        <strong>go()</strong><br>
        <strong>lenght()</strong><br>
    </p>
    <script>
        function getViews() {
            alert("You've accessed " + history.length + " web pages in this session.");
        }
    </script>
    <button type="button" onclick="getViews();">Get Views Count</button> lenght()
    <br><br>
    <script>
        function goBack() {
            window.history.back();
        }
    </script>
    <button type="button" onclick="goBack();"> Back</button> back()
    <br><br>
    <script>
        function goForward() {
            window.history.forward();
        }
    </script>
    <button type="button" onclick="goForward();">Go Forward</button> forward()
</body>
</html>







OUTPUT:
 

PROGRAM: (Location-object)
<!DOCTYPE html>
<html lang="en">
<body>
    <h2>JavaScript Location-Object </h2>
    <p>The list of Location Object Properties & Method is follows :<br>
        <strong>origin</strong><br>
        <strong>host</strong><br>
        <strong>href</strong><br>
        <strong>pathname</strong><br>
        <strong>reload</strong><br>
        <strong>replae</strong><br>
    </p>
    <p id="host"></p>
    <p id="origin"></p>
    <p id="host name"></p>
    <p id="path name"></p>
    <script>
        let host = location.host;
        let origin = location.origin;
        let hostname = location.hostname;
        let pathname = location.pathname;
        document.getElementById("host").innerHTML = "host  :" + host;
        document.getElementById("origin").innerHTML = "origin :" + origin;
        document.getElementById("host name").innerHTML = "host name :" + hostname;
        document.getElementById("path name").innerHTML = "pathname :" + pathname;
    </script>
    <button onclick="myFunction()" target="_blank">Replace document</button> replace method
    <script>
        function myFunction() {
            location.replace("https://www.youtube.com/")
        }
    </script>
</body>
</html>

OUTPUT:
 
PROGRAM: (Document-object)
<!DOCTYPE html>
<html>
<body>
    <h2>Finding DOM Elements by Id</h2>
    <p id="intro">Welcome Educba!</p>
    <p> Example demonstrates the <b>getElementsById</b>method.</p>
    <p id="demo"></p>
    <script>
        var Element1 = document.getElementById("intro");
        document.getElementById("demo").innerHTML = "Text from the intro paragraph " + Element1.innerHTML;
    </script>
</body>
</html>

OUTPUT:
  
c). Storing and Retrieving Cookies
PROGRAM:
<!DOCTYPE html>
<html lang="en">
<body>
    <h2>Storing and Retrieving Cookies</h2>
    <script>
        function WriteCookie() {
            var now = new Date();
            now.setMonth(now.getSeconds() + 2);
            cookievalue = escape(document.myform.customer.value) + ";"
            document.cookie = "name=" + cookievalue;
            document.cookie = "expires=" + now.toUTCString() + ";"
            document.write("Setting Cookies : " + "name=" + cookievalue);
        }
    </script>
    <form name="myform" action="">
        Enter name: <input type="text" name="customer" placeholder="Enter your name...." />
        <input type="button" value="Set Cookie" onclick="WriteCookie()" />
    </form>
</body>
</html>

OUTPUT:
 


PRACTICAL-06
a). XML file with EXTERNAL DTD and displaying it using CSS
PROGRAM: (for main XML file)
<?xml version="1.1" encoding="UTF-8"?>
<?xml-stylesheet type="text/css" href="./employee.css"  ?>
<!DOCTYPE employees SYSTEM "./desType.dtd" >
<employees>
  <emp id="A1"> 
    <name>Samir</name>
    <salary>65000</salary>
    <place>BHIWANDI</place>
  </emp>
  <emp id="A2">
    <name>Kahaf</name>
    <salary>35000</salary>
    <place>THANE</place>
  </emp>
  <emp id="A3">
    <name>Muqsit</name>
    <salary>25000</salary>
    <place>BHIWANDI</place>
  </emp>
</employees>  

PROGRAM: (for EXTERNAL DTD file)
<?xml version="1.1" encoding="UTF-8"?>
<!ELEMENT employees (emp+)>
<!ELEMENT emp (name,salary,place)>
<!ELEMENT name (#PCDATA)>
<!ELEMENT salary (#PCDATA)>
<!ELEMENT place (#PCDATA)>
<!ATTLIST emp id ID #REQUIRED>

PROGRAM: (for CSS file)
employees{
    font-size: 80%;
    margin: 0.5em;
    font-family: Verdana;
    display: block;
}

emp{
    display: block;
    border: 1px solid silver;
    margin: 0.5em;
    padding: 0.5em;
    background-color: cyan;
}
name,salary,place{
    display: block;
}

name{
    color: red;
    text-decoration: underline;
}
salary{
    color:green;
}
place{
    color:blue;
}

emp.special{
    background-color: mistyrose;
}


OUTPUT:
 





b). XML file with INTERNAL DTD and displaying it using XSL
PROGRAM: (for main XML file)
<?xml version="1.1" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="./des1.xsl"  ?>
<!-- <!DOCTYPE employees SYSTEM "./desType.dtd" > -->
<!DOCTYPE employees [
  <!ELEMENT employees (emp)+>
  <!ELEMENT emp (name,salary,place)>
  <!ELEMENT name (#PCDATA)>
  <!ELEMENT salary (#PCDATA)>
  <!ELEMENT place (#PCDATA)>
  <!ATTLIST emp id ID #REQUIRED>
]>
<employees>
  <emp id="A1"> 
    <name>Samir</name>
    <salary>65000</salary>
    <place>BHIWANDI</place>
  </emp>
  <emp id="A2">
    <name>Kahaf</name>
    <salary>35000</salary>
    <place>THANE</place>
  </emp>
  <emp id="A3">
    <name>Muqsit</name>
    <salary>25000</salary>
    <place>BHIWANDI</place>
  </emp>
</employees>  

PROGRAM: (for XSL file)
<xsl:stylesheet version="3.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
    <xsl:template match="/employees">
        <html>
            <body>
                <h2>Employees List</h2>
                <table border="2">
                    <tr style="background-color:cyan">
                        <th>NAME</th>
                        <th>SALARY</th>
                        <th>PLACE</th>
                    </tr>
                    <xsl:for-each select="emp">
                        <tr>
                            <td>
                                <xsl:value-of select="name" />
                            </td>
                            <td>
                                <xsl:value-of select="salary" />
                            </td>
                            <td>
                                <xsl:value-of select="place" />
                            </td>
                        </tr>
                    </xsl:for-each>
                </table>
            </body>
        </html>
    </xsl:template>
</xsl:stylesheet>

OUTPUT: 
 



	

 
PRACTICAL-07
Design a webpage to handle asynchronous requests using AJAX on
a). Mouseover
PROGRAM:
<html>

<head>
    <title>AJAX - Fetching Data On Mouse Hover</title>
    <style type="text/css">
        .img {
            height: 40%;
        }
    </style>
    <script>

        var XMLHttpRequestObject = false;
        if (window.XMLHttpRequest) {
            XMLHttpRequestObject = new XMLHttpRequest();
        }
        else if (window.ActiveXObject) {
            XMLHttpRequestObject = new ActiveXObject("Microsoft.XMLHTTP");
        }

        function getData(dataSource, divID) {
            if (XMLHttpRequestObject) {
                var obj = document.getElementById(divID);
                XMLHttpRequestObject.open("GET", dataSource);

                XMLHttpRequestObject.onreadystatechange = function () {
                    if (XMLHttpRequestObject.readyState == 4 && XMLHttpRequestObject.status == 200) {
                        obj.innerHTML = XMLHttpRequestObject.responseText;
                    }
                }
                XMLHttpRequestObject.send(null);
            }
        }

    </script>
</head>

<body>

    <h1 style="text-align:center;">Fetching data with Ajax</h1>

    <form>
        <img class="img" src="Images/first.jpg" onmouseover="getData('first.txt', 'targetDiv')">
        <img class="img" src="Images/second.jpg" onmouseover="getData('second.txt', 'targetDiv')">
        <img class="img" src="Images/third.jpg" onmouseover="getData('third.txt','targetDiv')">
    </form>

    <h1 style="text-align:center;">
        <div id="targetDiv">
            <h1>The fetched data will go here.</h1>
        </div>
    </h1>
</body>

</html>

Create your own custom data i.e. .txt file with appropriate data (data what will the images carry, I have created   .txt file such as first, third, second.txt).
OUTPUT:
 



b). Button Click
PROGRAM:
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Button Click</title>

<body>
    <h1>The XMLHttpRequest Object</h1>
    <p id="muqsit">Gojou Satoru is Weak</p>
    <button type="button" onclick="loadDoc()">
        Click here for Surprise
    </button>
    <script>
        function loadDoc(){
            var xhttp = new XMLHttpRequest();
            xhttp.open("GET", "first.txt",false);
            xhttp.send();
            document.getElementById("muqsit").innerHTML = xhttp.responseText;
        }
    </script>

</body>

</html>

OUTPUT: (before clicking on button)
 
OUTPUT: (after clicking on button)
 	


















PRACTICAL-08
Write PHP scripts for
a). Retrieving data from HTML forms
PROGRAM: (first create a main file for form(index.php))
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Document</title>
</head>
<body>
    <h1>Form Example</h1>
    <form action="mun.php" method="POST">
        Username: <input type="text" name="username" id="username">
        Password: <input type="password" name="password" id="password">
        <input type="submit" value="Submit">
    </form>
</body>
</html>

PROGRAM: (php file for form submission(mun.php))
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Document</title>
</head>
<body>
    <p>Your form is submitted</p>
    <?php
    $user = $_POST["username"];
    $pass = $_POST["password"];
    
    echo $user."</br>";
    echo $pass."</br>";
    ?>
</body>
</html>
   



OUTPUT:
 
OUTPUT:
 

	







b). Performing certain mathematical operations sauch as calculating factorial/finding Fibonacci Series/Displaying Prime Numbers in a given range/Evaluating Expressions/Calculating reverse of number
PROGRAM: (calculating factorial)
<?php  
function fact ($n)  
{  
    if($n <= 1)   
    {  
        return 1;  
    }  
    else   
    {  
        return $n * fact($n - 1);  
    }  
}  
echo "Factorial of 6 is " .fact(6);  
?>  

OUTPUT:
 




	


PROGRAM: (Evaluating Expressions)
<?php
$string = "beautiful";
$time = "winter";

$str = 'This is a $string $time morning!';
echo $str. "<br>";

eval("\$str = \"$str\";");
echo $str;
?>

OUTPUT:
 









PROGRAM: (Displaying Prime Numbers in a given range)
<?php
//See is a list of primer number below 
$num =10;
for( $j = 2; $j <= $num; $j++ )
{
    for( $k = 2; $k < $j; $k++ )
    {
    if( $j % $k == 0 )
        {
            break;
        }
    }
    if( $k == $j )
    echo "Prime Number : ", $j, "<br>";
}
?>

OUTPUT:
 








PROGRAM: (Calculating reverse of a number)
<?php  
$num = 8767998461;  
$revnum = 0;  
while ($num > 1)  
{  
$rem = $num % 10;  
$revnum = ($revnum * 10) + $rem;  
$num = ($num / 10);   
}  
echo "Reverse number of 8767998461 is: $revnum";  
?>

OUTPUT:
 









PROGRAM: (finding Fibonacci Series)
<!DOCTYPE html>
<html>
    <head>
        <title>Form</title>
    </head>
    <body>
        <form method="post">
        <table>
        <tr>
            <td>Enter Your Number</td>
            <td><input type="text" name="n" required/></td>
        </tr>
        <tr>
            <td colspan="2" align="center">
            <input type="submit" value="Print Fibonacci Series" name="check"/></td>
        </tr>
        </table>
        </form>
        <?php 
extract($_REQUEST);
if(isset($check))
{
    $num = 0;  
    $n1 = 0;  
    $n2 = 1;  
    echo "<h3>Fibonacci series for first $n numbers: </h3>";  
    echo "\n";  
    echo $n1.' '.$n2.' ';  
    while ($num < $n-2 )  
    {  
    $n3 = $n2 + $n1;  
    echo $n3.' ';  
    $n1 = $n2;  
    $n2 = $n3;  
    $num = $num + 1;  
    }
}
?>
</body>
</html>



OUTPUT:
 
















c). Working with Arrays
PROGRAM:
<h4>Working with Array in PHP</h4>
<?php
$education = array("Muntazim momin" => "K.M.E.S COLLEGE",
                   "Kahaf ansari" => "RAEES COLLEGE",
                   "Muqsit ansari" => "Senior KG");

foreach ($education as $key => $value){
    echo "<br> $key is studying in $value";
}
$education['Muntazim momin']= "60.00%";
$education['Kahaf ansari']= "79.00%";
$education['Muqsit ansari']= "A+";
echo "<br>";
echo 'Muntazim got '.$education['Muntazim momin']."<br />";
echo 'Kahaf got '.$education['Kahaf ansari']."<br />";
echo 'Muqsit got '.$education['Muqsit ansari']."<br />";
?>

OUTPUT:
 	


	

d). Working with Files (Reading/Writing)
PROGRAM: (for reading file (create your own .txt file to read))
<?php
$myfile = fopen("read.txt", "r") or die("Unable to open file!");
echo fread($myfile,filesize("read.txt"));
fclose($myfile);
?>

OUTPUT:
 

PROGRAM: (for writing file (create your own .txt file to write, it must be empty)
<?php  
$fp = fopen('write.txt', 'w')or die("Unable to open file!");//opens file in write-only mode  
fwrite($fp, 'Muntazim ');  
fwrite($fp, 'knows how to drive a lambo');  
fclose($fp);  
?>  	

OUTPUT:
 


PRACTICAL-09
Write PHP scripts for
a). Working with Databases(String Records/Reprieving Records and Displaying them)
PROGRAM: (to create database)
<?php

$servername = "localhost";
$username ="root";
$password ="";

$conn = mysqli_connect($servername,$username,$password);

//Die if  connection was not successful
if(!$conn){
    die("Sorry we failed to connect: ".mysqli_connect_error());

}
else{
    echo "Connection was successful<br>";
}

// Create a db
$sql = "CREATE DATABASE muqsit";
$result = mysqli_query($conn,$sql);

// Check for the database creation success
if($result){
    echo "The db was created successfully";
}
else{

    echo "The db was not created successfully because of this error-->".mysqli_error($conn);
}

?>




OUTPUT: (database “muqsit” has been created)
 	 

PROGRAM: (to create table)
<?php
$servername = "localhost";
$username ="root";
$password ="";
$database ="muqsit";
//Create a connection
$conn = mysqli_connect($servername,$username,$password,$database);
//Die if connection was not successful
if(!$conn){
    die("Sorry we failed to connect: ".mysqli_connect_error());
}
else{
    echo "Connection was successful<br>";
}
//Create a table in db
$sql = "CREATE TABLE `employee` (`sno` INT(11) NOT NULL , `Name` VARCHAR(11) NOT NULL , `age` INT(11) NOT NULL , `gender` VARCHAR(11) NOT NULL )";
$result = mysqli_query($conn,$sql);
// Check for the table creation success
if($result){
    echo "The table was created successfully!<br>";
}
else{
    echo "The table was not created successfully because of this error-->".mysqli_error($conn);
}
?>


OUTPUT: (table “employee” has been created)
 	 

PROGRAM: (to insert record in table)
<?php
$servername = "localhost";
$username ="root";
$password ="";
$database ="muqsit";

//Create a connection
$conn = mysqli_connect($servername,$username,$password,$database);

//Die if connection was not successful
if(!$conn){
    die("Sorry we failed to connect: ".mysqli_connect_error());
}
else{
    echo "Connection was successful<br>";
}

$serial="4";
$name="Muqsit";
$age="18";
$gender="Male";
//Sql query to be executed
$sql ="INSERT INTO `employee` (`sno`, `Name`, `age`, `gender`) VALUES ('$serial', '$name', '$age', '$gender')";
$result = mysqli_query($conn,$sql);

// Add a new employee to the employee table 
if($result){
    echo "The record has been inserted successfully!<br>";
}
else{
    echo "The record was not inserted successfully because of this error-->".
    mysqli_error($conn);
}

?>

OUTPUT: (record has been inserted)
 

 



PROGRAM: (to Reprieve Records and Displaying them)
<?php
$servername = "localhost";
$username ="root";
$password ="";
$database ="muqsit";

//Create a connection
$conn = mysqli_connect($servername,$username,$password,$database);
//Die if connection was not successful
if(!$conn){
    die("Sorry we failed to connect: ".mysqli_connect_error());
}
else{
    echo "Connection was successful<br>";
}

$sql ="SELECT * FROM `employee`";
$result = mysqli_query($conn,$sql);

//find the number of records returned
$num = mysqli_num_rows($result);
echo $num;
if($num>0){
    while($row =mysqli_fetch_assoc($result)){
        echo var_dump($row);
        echo"<br>";
    }
}
?>

OUTPUT:
 
b). Storing and Retrieving cookies

PROGRAM:
<?php

$cookie_name = "user_name";
$cookie_value = "Muntazim Momin";
//to set cookie in local browser
setcookie($cookie_name,$cookie_value,time() +(86400 * 30),"/");

//to retrieve cookie
if(!isset($_COOKIE[$cookie_name])){
    echo "This cookie is not set.";
}
else{
    echo "Cookie: ".$cookie_name." is set in clients browser and its value is<br>";
    echo $cookie_value;
}

?>

OUTPUT: (cookie stored in local browser)
 
OUTPUT: (retrieving cookie which stored in browser)
 
c). Storing and Retrieving Sessions
PROGRAM: (to store session)
<?php

session_start();
$_SESSION['username'] = "Kahaf";
$_SESSION['password'] = "Kahaf@123";

echo "We have saved your session";
?>


OUTPUT:
 
PROGRAM: (to retrieve session)
<?php
session_start();
if(isset($_SESSION['username'])){
    echo "Welcome ".$_SESSION['username'];
    echo "<br>Your password is ".$_SESSION['password'];
    echo "<br>";
}
else{
    echo "Please login to continue";
}
?>






OUTPUT:
 


















PRACTICAL-10

Design a webpage with some jQuery animation effects
PROGRAM:

<!DOCTYPE html>
<html>
<head>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.6.1/jquery.min.js"></script>
    <style>
        .redDiv {
            background-color: red;
            height: 100px;
            width: 100px;
        }
    </style>
    <script>
        $(document).ready(function () {

            $('#myDiv').animate({
                height: '200px',
                width: '200px'
            },
                5000,
                function () {
                    $('#msgDiv').append('Animation completed');
                });
        });
    </script>
</head>
<body>
    <h1>Demo: jQuery animate() method</h1>
    <div id="myDiv" class="redDiv">
    </div>
    <div id="msgDiv"></div>
</body>
</html>



OUTPUT: (before animation)

 

OUTPUT: (after animation)
 



