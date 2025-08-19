🏫 Overview

The School Management System is a C# Windows Forms desktop application that helps schools manage student and teacher data with a simple GUI. The system includes modules for authentication, adding students/teachers, and navigating via a dashboard.

📂 Project Structure & Key Files
1. Solution & Project Files

SchoolManagementSystem.sln → Visual Studio solution file.

SchoolManagementSystem.csproj → Project configuration (dependencies, build settings).

2. Authentication (Login)

LoginFormcs.cs → Handles login logic (username/password validation).

LoginFormcs.Designer.cs & .resx → GUI design and resources for the login screen.

Purpose: Ensures only authorized users can access the system.

3. Dashboard

DashboardForm.cs → Main dashboard after login.

DashboardForm.Designer.cs & .resx → GUI layout for the dashboard.

Purpose: Provides navigation to different modules (students, teachers, etc.).

4. Student Management

AddStudentData.cs → Logic for managing student data.

AddStudentForm.cs, .Designer.cs, .resx → Form to input student details.

AddStudentsForm.cs → Likely a variant of AddStudent, possibly for batch input.

Features:

Add new student records.

Store details like ID, Name, Class, Contact info.

5. Teacher Management

AddTeacherData.cs → Logic for teacher record management.

AddTeachersForm.cs, .Designer.cs, .resx → GUI for adding/managing teacher info.

Features:

Add new teacher records.

Maintain details such as ID, Name, Subject, Salary.

6. Application Core

Program.cs → Entry point of the application (Main method).

MainForm.cs, .Designer.cs, .resx → Likely the container for the main navigation window.

Form1.cs, .Designer.cs, .resx → Default form created by Visual Studio (possibly unused or for testing).

7. Database Support

SQLQuery1.sql & SQLQuery1v.sql → SQL scripts for creating/initializing database tables.

DLLs included: System.Data.SqlClient.dll → Indicates SQL Server is used for database operations.

Meaning: The app connects to a SQL Server database to persist student and teacher data.

8. Build Output

bin/Debug/net8.0-windows/SchoolManagementSystem.exe → Executable application.

Other .dll, .json, .pdb files → Dependencies and runtime configs for .NET.

🛠️ Technologies Used

Language: C#

Framework: .NET (Windows Forms, targeting .NET 8.0)

IDE: Visual Studio

Database: SQL Server (via System.Data.SqlClient)

▶️ How It Works (User Flow)

User opens the application → Login Form appears.

After authentication → redirected to the Dashboard.

From Dashboard:

Add or manage Student records.

Add or manage Teacher records.

Data is stored/retrieved from a SQL Server database.

🔮 Future Enhancements

Attendance tracking module.

Grade/marks management.

Role-based login (Admin, Teacher, Student).

Export data to PDF/Excel.

Cloud-hosted database integration.
