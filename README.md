# Task 1 — Spring Boot Greeting and MVC Application

A beginner Spring Boot web application created for Exercise 16, Task 1. This project introduces Spring Boot, a first controller, HTTP requests, the `@ResponseBody` annotation, and a simple server-rendered page using Spring MVC and Thymeleaf.

> **Platform:** Windows 10/11. The instructions and terminal commands in this README are written for Windows PowerShell and IntelliJ IDEA on Windows.

## Project goals

- Create a Spring Boot project with Maven and Java.
- Build and run the application on Windows.
- Create a controller that handles a browser `GET` request.
- Understand how `@ResponseBody` writes a method's return value to the HTTP response body.
- Render a Thymeleaf page using a model attribute.
- Serve a static image from the application's resources.

## Technologies

- Java (use the version configured in the project)
- Spring Boot
- Maven
- Spring Web
- Thymeleaf
- Lombok (if included in the project's Maven dependencies)

## Application features

### 1. Plain-text controller response

The first controller endpoint returns a greeting directly in the HTTP response body using `@ResponseBody` (or an equivalent `@RestController` method).

With the application running, open this address in a Windows web browser:

```text
http://localhost:8080/
```

The exercise example displays:

```text
Hello Vistula, in my first Spring controller.
```

### 2. Thymeleaf greeting page

The controller also provides a page endpoint that adds a `name` value to the Spring MVC `Model` and returns the `greeting` view. The page is rendered from `greeting.html` in the Thymeleaf templates directory.

Open:

```text
http://localhost:8080/greeting
```

You can provide a name with a query parameter:

```text
http://localhost:8080/greeting?name=Alex
```

The page uses the supplied name (or the controller's default value) and displays a static image stored in the application's resources.

## Project structure

The exact Java package name depends on the Spring Initializr metadata used when the project was created. The important Windows resource locations are:

```text
project-root\
├── pom.xml
├── mvnw.cmd
└── src\
    └── main\
        ├── java\
        │   └── <base-package>\
        │       ├── <application-main-class>.java
        │       └── controller\
        │           └── HelloController.java
        └── resources\
            ├── static\
            │   └── images\
            │       └── vistula.png
            └── templates\
                └── greeting.html
```

If your controller, image, or package has a different name or location in your local project, keep the README and code paths consistent with the actual files in the repository.

## Requirements for Windows

- Windows 10 or Windows 11.
- A JDK compatible with the Java version configured in `pom.xml`.
- IntelliJ IDEA (recommended for this exercise).
- Git for Windows (only if you plan to publish the project on GitHub).

To check whether Java is available, open **Windows PowerShell** and run:

```powershell
java -version
```

## Run the application on Windows

### Option A — IntelliJ IDEA

1. Open the project folder in IntelliJ IDEA.
2. Allow IntelliJ IDEA to import the Maven project and download its dependencies.
3. If dependencies do not load, right-click `pom.xml` in the Project panel and select **Maven → Reload Project**.
4. Open the class annotated with `@SpringBootApplication`.
5. Click the green Run icon next to the class or its `main` method.
6. Wait until the Run console reports that the application has started.
7. Open `http://localhost:8080/` or `http://localhost:8080/greeting` in your Windows browser.

### Option B — Windows PowerShell

1. Open the project folder in File Explorer.
2. Open that folder in Windows PowerShell (for example, use the File Explorer address bar, type `powershell`, and press Enter).
3. Run the Maven Wrapper command from the project root:

```powershell
.\mvnw.cmd spring-boot:run
```

To stop the application, press `Ctrl + C` in PowerShell or use the Stop control in IntelliJ IDEA.

## Notes

- The application listens on port `8080` unless the port is changed in its configuration.
- `@ResponseBody` tells Spring to write the method's return value to the HTTP response body instead of resolving it as a view name.
- Returning `"greeting"` from a `@Controller` method resolves the Thymeleaf template named `greeting.html` when the required model and view configuration is present.
- Static resources are served from `src\main\resources\static\`.
- The Thymeleaf page belongs in `src\main\resources\templates\`.

## Exercise reference

Exercise 16, Task 1: create a Spring Boot project, implement the first controller and HTTP request, use `@ResponseBody`, and extend the application with a Thymeleaf greeting view and an image.
