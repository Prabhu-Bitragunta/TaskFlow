# TaskFlow – Task Management System

TaskFlow is a Java-based web application designed to help users efficiently manage their daily tasks. It provides user registration, authentication, and task management functionalities through a simple and intuitive web interface.

The application is developed using **Java Servlets, JSP, JDBC, and MySQL**, following the MVC architecture and DAO design pattern.

## 🚀 Features

### User Management
- User registration with input validation.
- Login authentication using email and password.
- Session-based user authentication.
- User-specific task management.

### Task Management
- Create new tasks.
- View all personal tasks.
- Update existing task details.
- Delete tasks.
- Manage tasks independently for each user.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java | Backend development |
| Java Servlets | Request processing and business logic |
| JSP | Dynamic web pages |
| JDBC | Database connectivity |
| MySQL | Data persistence |
| HTML5 | Frontend structure |
| CSS3 | UI styling |
| Apache Tomcat | Application server |
| Eclipse IDE | Development environment |

## 🏗️ Architecture

The application follows the **Model-View-Controller (MVC)** architecture along with the **DAO (Data Access Object)** design pattern.

- **Model:** Represents application entities such as User and Task.
- **View:** JSP pages display application data and user interfaces.
- **Controller:** Servlets process HTTP requests and coordinate application operations.
- **DAO:** Handles database interactions using JDBC.

## 📂 Project Structure

```text
Task Management System/
│
├── src/main/java/
│   └── com/taskmgmt/
│       ├── controller/
│       ├── dao/
│       ├── model/
│       └── utility/
│           └── DBConnection.java
│
├── src/main/webapp/
│   ├── css/
│   ├── images/
│   ├── register.jsp
│   ├── login.jsp
│   └── dashboard.jsp
│
└── WEB-INF/
    └── web.xml
```

*Note: Adjust the structure to match your actual project.*

## 🗄️ Database Configuration

**Database:** MySQL

Create the database:

```sql
CREATE DATABASE taskmgmt;
```

### Environment Variables

Database credentials are configured using environment variables instead of hardcoding sensitive information in the source code.

Configure the following Windows environment variables:

| Variable | Example |
|---|---|
| DB_URL | jdbc:mysql://localhost:3306/taskmgmt |
| DB_USERNAME | root |
| DB_PASSWORD | Your MySQL password |

Set them using Windows CMD:

```cmd
setx DB_URL "jdbc:mysql://localhost:3306/taskmgmt"
setx DB_USERNAME "root"
setx DB_PASSWORD "your_mysql_password"
```

Restart your IDE after configuring the environment variables.

The application retrieves these values using Java's `System.getenv()` method.

```java
String url = System.getenv("DB_URL");
String username = System.getenv("DB_USERNAME");
String password = System.getenv("DB_PASSWORD");
```

## ⚙️ Installation and Setup

1. Clone the repository:

   ```bash
   git clone <your-repository-url>
   ```

2. Import the project into Eclipse IDE.

3. Configure Apache Tomcat Server.

4. Create the MySQL database:

   ```sql
   CREATE DATABASE taskmgmt;
   ```

5. Configure the database environment variables.

6. Ensure the MySQL Connector/J dependency is available in the project.

7. Restart Eclipse to load the environment variables.

8. Run the application on Apache Tomcat.

9. Open the application:

   ```text
   http://localhost:8080/TaskManagement/
   ```

## 🔄 Application Workflow

1. New users register by providing their details.
2. Registered users log in using their credentials.
3. After successful authentication, users access their dashboard.
4. Users can create, view, update, and delete their tasks.
5. Task information is stored in the MySQL database using JDBC.
6. Session management maintains the user's authenticated state.

## 🎯 Key Learning Outcomes

- Implemented MVC architecture in a Java web application.
- Gained practical experience with Java Servlets and JSP.
- Performed database CRUD operations using JDBC.
- Implemented session-based authentication.
- Applied the DAO design pattern for database operations.
- Used environment variables to externalize database credentials.
- Integrated Java applications with MySQL.

## 👨‍💻 Author

**Prabhu Anil Kumar**

B.Tech – Information Technology

GitHub: [Prabhu-Bitragunta](https://github.com/Prabhu-Bitragunta)

---

⭐ If you find this project useful, consider giving it a star!
