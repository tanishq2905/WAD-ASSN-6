# WAD-ASSN-6

## Project Overview
This project is a Java web application demonstrating JDBC (Java Database Connectivity) to perform operations on student and employee databases. The application is structured for ease of understanding and maintainability.

## Project Structure:
```
WAD-ASSN-6/
├── pom.xml               // Maven build configuration
├── README.md             // Project documentation
├── src/
│   └── main/
│       └── webapp/
│           ├── WEB-INF/
│           │   └── web.xml               // Servlet configuration
│           ├── jsp/                       // JSP pages for forms/results
│           └── servlet/                   // Java Servlet classes
│               ├── StudentServlet.java    // Class for managing students
│               └── EmployeeServlet.java   // Class for managing employees
├── jdbc/                      // JDBC utility classes
│   ├── DatabaseConnection.java          // Database connection utility
│   └── JdbcUtils.java                  // Utility methods for JDBC operations
├── sql/                       // SQL scripts for database creation and sample data
│   ├── student.sql                // SQL script for student database
│   └── employee.sql               // SQL script for employee database
├── config/                    // Sample configuration files
│   └── sample-config.properties  // Sample properties file
```

## Setup Instructions
1. **Clone the Repository:**
   ```bash
   git clone https://github.com/tanishq2905/WAD-ASSN-6.git
   cd WAD-ASSN-6
   ```

2. **Build the Project:**
   Make sure you have Maven installed. Run the following command:
   ```bash
   mvn clean install
   ```

3. **Deploy the Application:**
   Deploy the generated WAR file in a servlet container such as Apache Tomcat.

4. **Setup Databases:**
   Execute the SQL scripts located in the `sql/` directory to set up the student and employee databases.

5. **Run the Application:**
   Access the application through the web browser as per your servlet container’s configuration.

## Additional Information
- This project follows MVC architecture to separate the business logic, presentation, and data access layers.
- Ensure that your database credentials and connection details are properly configured in the `sample-config.properties` file before running the application.

## Authors
- **Tanishq** - Initial work

## License
This project is licensed under the MIT License.