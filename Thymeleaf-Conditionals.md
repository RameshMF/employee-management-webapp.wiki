# if and unless conditions
## Create handler method
```java
    // if-unless condition
    @GetMapping("if-unless")
    public String ifUnless(Model model){
        User ramesh = new User("ramesh","ramesh@gmail.com", "ADMIN", "M");
        User admin = new User("admin","admin@gmail.com", "ADMIN", "M");
        User meena = new User("meena","meena@gmail.com", "USER", "F");
        List<User> users = new ArrayList<>();
        users.add(ramesh);
        users.add(admin);
        users.add(meena);
        model.addAttribute("users", users);
        return "if-unless";
    }
```
## Create Thymeleaf template - if-unless.html
```html
<!DOCTYPE html>
<html lang="en"
      xmlns:th="http://www.thymeleaf.org"
>
<head>
    <meta charset="UTF-8">
    <title>User Management</title>
</head>
<body>
<table border="1">
    <thead>
    <tr>
        <th>Name</th>
        <th>Email</th>
        <th>Role</th>
        <th>Gender</th>
    </tr>
    </thead>
    <tbody>
    <tr th:each="user : ${users}">
        <td th:text="${user.name}"></td>
        <td th:text="${user.email}"></td>
        <td th:text="${user.role}"></td>
        <td>
            <a class="btn btn-primary" th:if="${user.role} == 'ADMIN'">Update</a>
            <a class="btn btn-danger" th:if="${user.role} == 'ADMIN'">Delete</a>
            <a class="btn btn-primary" th:unless="${user.role} == 'ADMIN'">View</a>
        </td>
    </tr>
    </tbody>
</table>
</body>
</html>
```
# switch - case condition
## Create handler method
```java
    @GetMapping("switch-case")
    public String user(Model model){
        User user = new User("ramesh","ramesh@gmail.com", "ADMIN", "M");
        model.addAttribute("user", user);
        return "switch-case";
    }
```
## Create Thymeleaf template - switch-case.html
```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">

<head>
    <meta charset="ISO-8859-1">
    <title>Thymeleaf switch case Demo</title>

    <link th:href="@{/css/bootstrap.min.css}" rel="stylesheet" />
</head>

<body>
<div class="container">
    <div class="row">
        <h1>Thymeleaf switch case demo</h1>
        <h4 th:utext="${user.name}"></h4>
        <div th:switch="${user.role}">
            <p th:case="'ADMIN'">User is an administrator</p>
            <!-- * for default case -->
            <p th:case="*">User is some other thing</p>
        </div>
    </div>

</div>
</body>

</html>
```