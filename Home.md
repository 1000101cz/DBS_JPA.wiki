## Required Features

### ManyToMany

@ManyToMany relation is used in file [ManufacturingPlant.java](https://github.com/1000101cz/DBS_JPA/blob/master/src/main/java/main/model/ManufacturingPlant.java) for connection between employees and plants (as one employee can work on more positions in different plants). 

### Inheritance

I used inheritance for class [Intern](https://github.com/1000101cz/DBS_JPA/blob/master/src/main/java/main/model/Intern.java). This class extends class [Employee](https://github.com/1000101cz/DBS_JPA/blob/master/src/main/java/main/model/Employee.java).

## DAO Layer

I have created DAO files with simple functions for all tables in my database. Here is folder with all of them. [Link](https://github.com/1000101cz/DBS_JPA/tree/master/src/main/java/main/dao)

I have created more complex functions for these tables:

 - [EmailContact](https://github.com/1000101cz/DBS_JPA/blob/master/src/main/java/main/dao/EmailContactDAO.java)

 - [Employee](https://github.com/1000101cz/DBS_JPA/blob/master/src/main/java/main/dao/EmployeeDAO.java)

 - [ManufacturingPlant](https://github.com/1000101cz/DBS_JPA/blob/master/src/main/java/main/dao/ManufacturingPlantDAO.java)

## 5 Function calls

All functions are called with simple commands from [Main.java file](https://github.com/1000101cz/DBS_JPA/blob/master/src/main/java/main/Main.java)

### 1. Get list of all manufacturing plants

 Print formatted list of all plants (addresses and IDs). This is done with function **printAllPlantsList** implemented in [ManifacturingPlantDAO](https://github.com/1000101cz/DBS_JPA/blob/master/src/main/java/main/dao/ManufacturingPlantDAO.java).

### 2. Change employee's address (employee_id and new address given)

   Change address (street, city, zip) of existing employee. Function **changeAddress** from [EmployeeDAO](https://github.com/1000101cz/DBS_JPA/blob/master/src/main/java/main/dao/EmployeeDAO.java) is used.

### 3. Remove email contact on employee (employee_id and email given, because each employee can have multiple emails)

   Remove existing email contact on employee. I used **removeByEmailAndEmployeeID** function from [EmailContactDAO](https://github.com/1000101cz/DBS_JPA/blob/master/src/main/java/main/dao/EmailContactDAO.java).

### 4. Create email contact on employee (employee_id and email given)

   Create new email contact on employee. Done with function **createNewContact** from [EmailContactDAO](https://github.com/1000101cz/DBS_JPA/blob/master/src/main/java/main/dao/EmailContactDAO.java).

### 5. Change salary of all employees on selected position (CP4 Transaction alternative)

   Increase/Decrease salary of all employees on selected position. Via function **changeSalaryForPosition** from [EmployeeDAO](https://github.com/1000101cz/DBS_JPA/blob/master/src/main/java/main/dao/EmployeeDAO.java).
