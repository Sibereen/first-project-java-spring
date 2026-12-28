Task 1 — Spring Boot Greeting and MVC Application
A beginner Spring Boot web application created for Exercise 16, Task 1. It demonstrates a first Spring controller, a plain-text HTTP response using `@ResponseBody`, and a server-rendered greeting page using Spring MVC and Thymeleaf.
> \*\*Platform:\*\* Windows 10/11. The setup and commands below are for Windows PowerShell and IntelliJ IDEA on Windows.
Application description
This application demonstrates two browser use cases:
Plain response: the root endpoint (`GET /`) returns a greeting directly in the HTTP response body. The controller uses `@ResponseBody` so Spring writes the returned text to the response instead of looking for a template.
Greeting view: the `/greeting` endpoint adds a `name` value to the Spring MVC `Model` and returns the `greeting` view. Thymeleaf renders `greeting.html`, which displays the greeting, a short paragraph, and the Vistula University image.
Try the application in a browser
With the application running, open:
```text
http://localhost:8080/
http://localhost:8080/greeting
http://localhost:8080/greeting?name=Alex
```
The first URL displays the plain-text controller response. The second and third display the Thymeleaf greeting page; the query parameter supplies the name.
Technologies used
Java (use the JDK version configured in `pom.xml`)
Spring Boot
Spring Web / Spring MVC
Thymeleaf
Maven and the Maven Wrapper
IntelliJ IDEA (Windows)
Lombok may be present in the generated Maven dependencies, depending on the project configuration.
Screenshots — application in action
The following screenshots show the project running and its use cases. They are stored in the repository under `screenshots\\` and are displayed here directly in the GitHub README.
1. IntelliJ IDEA project, Thymeleaf template, and running Spring Boot application
![IntelliJ IDEA showing greeting.html and the running Spring Boot application](screenshots/01-intellij-template-and-running-app.jpg)
2. Plain-text response from the first controller (`GET /`)
![Browser displaying the plain-text Spring controller greeting](screenshots/02-browser-plain-response.jpg)
3. Thymeleaf greeting page with the Vistula University image (`GET /greeting`)
![Browser displaying the rendered Thymeleaf greeting page and Vistula image](screenshots/03-browser-thymeleaf-greeting-and-vistula-logo.jpg)
Project structure
The main folders are organised as follows (the exact Java package name follows the project metadata):
```text
project-root\\
├── README.md
├── pom.xml
├── mvnw.cmd
└── src\\
    └── main\\
        ├── java\\
        │   └── <base-package>\\
        │       ├── <application-main-class>.java
        │       └── controller\\
        │           └── HelloController.java
        └── resources\\
            ├── static\\
            │   └── images\\
            │       └── VistulaUniversity-logo.jpg
            └── templates\\
                └── greeting.html
```
The screenshot of the project shows the image file and the Thymeleaf template. Keep the name used in the `<img>` element consistent with the actual image filename in `src\\main\\resources\\static\\images\\`.
Requirements — Windows
Windows 10 or Windows 11
A JDK compatible with the Java version in `pom.xml`
IntelliJ IDEA
Git for Windows (to publish the project on GitHub)
Check Java from Windows PowerShell:
```powershell
java -version
```
Run the application on Windows
Option A — IntelliJ IDEA
Open the project folder in IntelliJ IDEA.
Allow IntelliJ IDEA to import the Maven project and download dependencies.
If dependencies do not load, right-click `pom.xml` in the Project panel and choose Maven → Reload Project.
Open the class annotated with `@SpringBootApplication`.
Click the green Run icon next to the class or its `main` method.
Wait for the Run console to report that the application has started.
Open `http://localhost:8080/` or `http://localhost:8080/greeting` in a Windows browser.
Option B — Windows PowerShell
Open the project folder in File Explorer.
Open Windows PowerShell in that folder (for example, type `powershell` in File Explorer's address bar and press Enter).
Run:
```powershell
.\\mvnw.cmd spring-boot:run
```
To stop the application, press `Ctrl + C` in PowerShell or click Stop in IntelliJ IDEA.
Concepts demonstrated
`@Controller` marks a class as a Spring MVC controller.
`@ResponseBody` writes a method's return value directly to the HTTP response body.
`Model` passes values from the controller to the view.
Returning `"greeting"` resolves the Thymeleaf template `greeting.html` when the controller is configured to return a view.
Static images are served from `src\\main\\resources\\static\\`.
Exercise reference
Exercise 16, Task 1: create a Spring Boot project, implement the first controller and HTTP request, use `@ResponseBody`, and extend the application with a Thymeleaf greeting page and an image.
