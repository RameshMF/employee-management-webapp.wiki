# Form Handling in Thymeleaf Template - Create Handler Method to Return Register Page
## 1. Create Handler Method to Return Register Page
```java
package net.javaguides.thymeleaf.controller;

import net.javaguides.thymeleaf.model.UserForm;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PostMapping;

import java.util.Arrays;
import java.util.List;

@Controller
public class FormController {

    @GetMapping("register")
    public String userForm(Model model){
        // Empty UserForm model object to store form data
        UserForm userForm = new UserForm();
        model.addAttribute("userForm", userForm);

        List<String> listProfession = Arrays.asList("Developer", "Tester", "Architect");
        model.addAttribute("listProfession", listProfession);
        return "register-form";
    }
}
```
## 2. Create UserForm Model class
```java
package net.javaguides.thymeleaf.model;

import java.util.Date;

public class UserForm {
    private String name;
    private String email;
    private String password;
    private String gender;
    private String address;
    private boolean married;
    private String profession;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }

    public String getGender() {
        return gender;
    }

    public void setGender(String gender) {
        this.gender = gender;
    }

    public String getAddress() {
        return address;
    }

    public void setAddress(String address) {
        this.address = address;
    }

    public boolean isMarried() {
        return married;
    }

    public void setMarried(boolean married) {
        this.married = married;
    }

    public String getProfession() {
        return profession;
    }

    public void setProfession(String profession) {
        this.profession = profession;
    }

    @Override
    public String toString() {
        return "UserForm{" +
                "name='" + name + '\'' +
                ", email='" + email + '\'' +
                ", password='" + password + '\'' +
                ", gender='" + gender + '\'' +
                ", address='" + address + '\'' +
                ", married=" + married +
                ", profession='" + profession + '\'' +
                '}';
    }
}
```
# Form Handling in Thymeleaf Template - Design User Registration Form
## 1. Design User Registration Form
create register-form.html and design the User registration form
```html
<!DOCTYPE html>
<html lang="en"
    xmlns:th="http://www.thymeleaf.org"
>
<head>
    <meta charset="UTF-8">
    <title>User Registration</title>
    <style type="text/css">
    label {
        display: inline-block;
        width: 200px;
        margin: 5px;
        text-align: left;
    }
    input[type=text], input[type=password], select {
        display: inline-block;
        width: 200px;
    }
    input[type=radio] {
        margin-left: 45px;
    }
    input[type=checkbox] {
        margin-right: 190px;
    }
    button {
        padding: 5px;
        margin: 10px;
    }
</style>
</head>
<body>
<div align="center">
    <div  style="border-style:solid; width: 500px">
        <h1>User Registration</h1>
        <form action="#" th:action="@{/register/save}" method="post" th:object="${userForm}">
            <label>Full name:</label>
            <input type="text" th:field="*{name}" /><br/>

            <label>E-mail:</label>
            <input type="text" th:field="*{email}" /><br/>

            <label>Password:</label>
            <input type="password" th:field="*{password}" /><br/>

            <label>Gender:</label>
            <input type="radio" th:field="*{gender}" value="Male" />Male
            <input type="radio" th:field="*{gender}" value="Female" />Female<br/>

            <label>Profession:</label>
            <select th:field="*{profession}">
                <option th:each="p : ${listProfession}" th:value="${p}" th:text="${p}" />
            </select>
            <br/>

            <label>Address:</label>
            <textarea rows="5" cols="25" th:field="*{address}"></textarea>
            <br/>
            <button type="submit">Register</button>
        </form>
    </div>
</div>
</body>
</html>
```
# Form Handling in Thymeleaf Template - Display User Registration Form Data
## 1. Create handler method to handle form submission request
```java
    @PostMapping("register/save")
    public String submitForm(@ModelAttribute("userForm") UserForm user,
                             Model model) {
        System.out.println(user.toString());
        model.addAttribute("userForm", user);
        return "register-success";
    }
```
## 2. Create Thymeleaf template - register-success.html
```html
<!DOCTYPE html>
<html lang="en"
    xmlns:th="http://www.thymeleaf.org"
>
<head>
    <meta charset="UTF-8">
    <title>User Registration</title>
</head>
<body>
<div align="center">
    <h1>Registered User Information</h1>
    <div>
        <p>Name: <strong th:text="${userForm.name}"></strong></p>
        <p>Email: <strong th:text="${userForm.email}"></strong></p>
        <p>Password: <strong th:text="${userForm.password}"></strong></p>
        <p>Gender: <strong th:text="${userForm.gender}"></strong></p>
        <p>Address: <strong th:text="${userForm.address}"></strong></p>
        <p>Married: <strong th:text="${userForm.married}"></strong></p>
<!--        <p th:text="${userForm.birthday}"></p>-->
        <p>Profession: <strong th:text="${userForm.profession}"></strong></p>
    </div>
</div>
</body>
</html>
```