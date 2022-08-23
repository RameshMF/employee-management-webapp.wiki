# Thymeleaf Standard Expressions
## 1. Variable expressions
### 1. Create a handler method to handle http://localhost:8080/variable-expression request
```java
    @GetMapping("message")
    public String message(Model model){
        model.addAttribute("message", "Hello World!");
        return "message";
    }

    @GetMapping("variable-expression")
    public String variableExpression(Model model){
        User user = new User("ramesh","ramesh@gmail.com", "ADMIN", "M");
        model.addAttribute("user", user);
        return "variable-expression";
    }
```
### 2. Thymeleaf template with Variable expressions
```html
<!DOCTYPE html>
<html lang="en"
      xmlns:th="http://www.thymeleaf.org"
>
<head>
    <meta charset="UTF-8">
    <title>Variable Expression</title>
</head>
<body>
<h1>Variable Expression Demo:</h1>
<h2>User Details</h2>
<div>
    <p>Name: <strong th:text="${user.name}"></strong></p>
    <p>Email: <strong th:text="${user.email}"></strong></p>
    <p>Role: <strong th:text="${user.role}"></strong></p>
    <p>Gender: <strong th:text="${user.gender}"></strong></p>
</div>
</body>
</html>
```
## 2. Selection expressions
### 1. Create a handler method to handle the http://localhost:8080/variable-expression request
```java
    @GetMapping("selection-expression")
    public String selectionExpression(Model model){
        User user = new User("ramesh","ramesh@gmail.com", "ADMIN", "M");
        model.addAttribute("user", user);
        return "selection-expression";
    }
```
### 2. Thymeleaf template with Selection expressions
```html
<!DOCTYPE html>
<html lang="en"
      xmlns:th="http://www.thymeleaf.org"
>
<head>
    <meta charset="UTF-8">
    <title>Selection Expression</title>
</head>
<body>
<h1>Selection Expression Demo:</h1>
<h2>User Details</h2>
<div th:object="${user}">
    <p>Name: <strong th:text="*{name}"></strong></p>
    <p>Email: <strong th:text="*{email}"></strong></p>
    <p>Role: <strong th:text="*{role}"></strong></p>
    <p>Gender: <strong th:text="*{gender}"></strong></p>
</div>
</body>
</html>
```
## 3. Message Expressions
### 1. Create messages.properties file and add the following content
```properties
app.name=Blog Application
welcome.message=Hello, welcome to our blog application 
```
### 2. Create a handler method to handle the http://localhost:8080/message-expression request
```java
    @GetMapping("message-expression")
    public String messageExpression(){
        return "message-expression";
    }
```
### 3. Thymeleaf template with Message expressions
```html
<!DOCTYPE html>
<html lang="en"
      xmlns:th="http://www.thymeleaf.org"
>
<head>
    <meta charset="UTF-8">
    <title>Message Expression</title>
</head>
<body>
    <h1>Message Expression Demo:</h1>
    <h2 th:text="#{app.name}"></h2>
    <h2 th:text="#{welcome.message}"></h2>
</body>
</html>
```
## 4. Link Expression
### 1. Create a handler method to handle the http://localhost:8080/message-expression request
```java
    @GetMapping("link-expression")
    public String linkExpression(Model model){
        model.addAttribute("id", "1");
        return "link-expression";
    }
```
### 2. Thymeleaf template with Link expressions
1. How to define a link in the Thymeleaf template
```html
    <a th:href="@{/message}"> HelloWorld Link</a>
```
2. How to define link for external CSS file
```html
    <link th:href="@{/css/demo.css}" rel="stylesheet" />
```
3. How to define a parameter in a URL using Link expressions
```html
    <a th:href="@{/message/{id}(id=${id})}"> Link with Parameter</a>
```
Complete code:
```
<!DOCTYPE html>
<html lang="en"
      xmlns:th="http://www.thymeleaf.org"
>
<head>
    <meta charset="UTF-8">
    <title>Link Expressions</title>
    <link th:href="@{/css/demo.css}" rel="stylesheet" />
</head>
<body>
    <a th:href="@{/message}"> HelloWorld Link</a>
    <a th:href="@{/message/{id}(id=${id})}"> Link with Parameter</a>
</body>
</html>
```
## 5. Fragment Expressions
### common/header.html
```html
<!DOCTYPE html>
<html lang="en"
      xmlns:th="http://www.thymeleaf.org"
>
<head>
    <meta charset="UTF-8">
    <title>Header</title>
</head>
<body>
<div th:fragment="header">
<h1>Header Part</h1>
<hr/>
</div>
</body>
</html>
```
### common/footer.html
```html
<!DOCTYPE html>
<html lang="en"
      xmlns:th="http://www.thymeleaf.org"
>
<head>
    <meta charset="UTF-8">
    <title>Footer</title>
</head>
<body>
<div th:fragment="footer">
<hr/>
<h1>Footer Part</h1>
</div>
</body>
</html>
```
### Create handler method
```java
    @GetMapping("fragment-expression")
    public String fragmentExpression(){
        return "fragment-expression";
    }
```
### Thymeleaf template with fragment expressions
```html
<!DOCTYPE html>
<html lang="en"
      xmlns:th="http://www.thymeleaf.org"
>
<head>
    <meta charset="UTF-8">
    <title>Fragment Expression</title>
</head>
<body>
<div th:replace="~{common/header :: header }"></div>
<div>
    <h1> Page Body</h1>
</div>
<div th:replace="~{common/footer :: footer}"></div>
</body>
</html>
```

