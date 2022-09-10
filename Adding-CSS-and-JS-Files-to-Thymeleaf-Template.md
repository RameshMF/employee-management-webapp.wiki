# Adding Custom CSS and JS Files to Thymeleaf Template

## create a handler method to handle the request and return view
```java
    @GetMapping("custom-css-js")
    public String demo(){
        return "custom-css-js";
    }
```
## Create a thymeleaf template
```java
<!DOCTYPE html>
<html lang="en"
      xmlns:th="http://www.thymeleaf.org"
>
<head>
    <meta charset="UTF-8">
    <title>Hello</title>
    <link th:href="@{/css/main.css}" rel="stylesheet">
</head>
<body>
   <div class="center">
       <h2>Page Heading</h2>
       <p>Demo to add custom css and JS to Thymeleaf Template</p>
       <button type="button" th:onclick="showAlert()"> Show Alert</button>
   </div>
<script th:src="@{/js/main.js}" type="text/javascript"></script>
</body>
</html>
```
## main.css
```
h2 {
    text-transform: uppercase;
}

.center {
  margin: auto;
  width: 50%;
  border: 3px solid green;
  padding: 10px;
}

p {
    font-size: 15px;
}
```
## main.js
```
function showAlert(){
    alert("Add Custom CSS and JS to Thymeleaf Template");
}
```
# Adding Bootstrap CSS to Thymeleaf Template
## Add handler method
```java
    @GetMapping("bootstrap")
    public String demo1(){
        return "bootstrap";
    }
```
## create bootstrap.html Thymeleaf template
```html
<!DOCTYPE html>
<html lang="en"
      xmlns:th="http://www.thymeleaf.org"
>
<head>
    <meta charset="UTF-8">
    <title>Hello</title>
    <link th:href="@{/css/bootstrap.min.css}" rel="stylesheet">
</head>
<body>
   <div class="container">
       <h1 class="text-center">Page Heading</h1>
       <table class="table table-striped table-bordered">
           <thead class="table-dark">
                <tr>
                    <th>First Name</th>
                    <th>Last Name</th>
                </tr>
           </thead>
           <tbody>
                <tr>
                    <td>Ramesh</td>
                    <td>Fadatare</td>
                </tr>
                <tr>
                    <td>Umesh</td>
                    <td>Fadatare</td>
                </tr>
           </tbody>
       </table>
   </div>
</body>
</html>
```
## Download and add bootstrap.min.css file