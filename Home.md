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

![image](https://github.com/1000101cz/DBS_JPA/assets/71834145/08d7cb38-541a-40a9-a2de-f0414d0ee220)


### 2. Change employee's address (employee_id and new address given)

   Change address (street, city, zip) of existing employee. Function **changeAddress** from [EmployeeDAO](https://github.com/1000101cz/DBS_JPA/blob/master/src/main/java/main/dao/EmployeeDAO.java) is used.

![image](https://github.com/1000101cz/DBS_JPA/assets/71834145/a59cfca1-4039-4aa9-9726-e9eab5b77862)

### 3. Remove email contact on employee (employee_id and email given, because each employee can have multiple emails)

   Remove existing email contact on employee. I used **removeByEmailAndEmployeeID** function from [EmailContactDAO](https://github.com/1000101cz/DBS_JPA/blob/master/src/main/java/main/dao/EmailContactDAO.java).

![image](https://github.com/1000101cz/DBS_JPA/assets/71834145/ac4f3c36-53e8-479b-aa6d-8ebd604542ab)

![image](https://github.com/1000101cz/DBS_JPA/assets/71834145/52b87ab1-6fa0-4a79-a547-e60352581a3c)

### 4. Create email contact on employee (employee_id and email given)

   Create new email contact on employee. Done with function **createNewContact** from [EmailContactDAO](https://github.com/1000101cz/DBS_JPA/blob/master/src/main/java/main/dao/EmailContactDAO.java).

![image](https://github.com/1000101cz/DBS_JPA/assets/71834145/0ebeec2a-df1b-4662-9eac-7229ceb5917c)

![image](https://github.com/1000101cz/DBS_JPA/assets/71834145/6c59b399-304a-4ba1-b9af-47a8414e8255)

### 5. Change salary of all employees on selected position (CP4 Transaction alternative)

   Increase/Decrease salary of all employees on selected position. Via function **changeSalaryForPosition** from [EmployeeDAO](https://github.com/1000101cz/DBS_JPA/blob/master/src/main/java/main/dao/EmployeeDAO.java).

![image](https://github.com/1000101cz/DBS_JPA/assets/71834145/76b68d25-c904-4b5f-a418-6a675ba6adde)

![image](https://github.com/1000101cz/DBS_JPA/assets/71834145/ad0cfdc8-2cea-458a-bcb1-c1006551cbce)

![image](https://github.com/1000101cz/DBS_JPA/assets/71834145/1d52f20b-c555-4a89-a408-26ce3d4cb8c2)

