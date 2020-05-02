## Prerequisites
This project was developed in:
* [IntelliJ IDEA 2019/2020](https://www.jetbrains.com/idea/download)
* [NodeJs 12.16.2](https://nodejs.org/en/download)
* [PostgreSQL 12](https://www.postgresql.org/download)
<br>
Any other version of the mentioned tools should work. Download and install them.
<br>
When installing PostgreSQL, check the box that suggests you to install PgAdmin as well. Otherwise, you can use any other RDMS tools like: DBeaver, or the integrated database tool from IntelliJ IDEA.
<br>
When installing NodeJs, make sure you select the option that adds it to PATH system variable.
<br><br>
After you installed NodeJs, you need to install the Angular CLI. Open a command line, and execute the following command:
<br>
<b>npm install -g @angular/cli</b>
<br>

## Installation
### Step 1 - Project pulling
Open Intellij IDEA, and select the option: "Get from version control". The IDE will ask you to enter the version control system you want to use, provide the URL of the repository to pull the project from, and the destination path. If you don't have Git installed, the IDE will suggest you to install it automatically.<br>
In the URL textbox, enter the following URL:
<br>
`https://github.com/VariableTalisman/Ader.git`
<br>
As the destination path, choose any. The overall window should look like this:
<br>
<div align="center">[[images/pull_window.png]]</div>
<br>
After pressing "Clone", the project will be pulled from the repository and automatically opened, after which, the IDE will start resolving project dependencies, and once it's done, we are ready to proceed to the next step.
### Step 2 - Dependencies
In Step 1, our IDE resolved all the required dependencies for our Spring application, but it did not do the same thing for our Angular application. We have to do it manually. To do that, go to:
<br>
<b>[ADER_ROOT_PATH]/Frontend/src/main/web</b>
<br>
open a command line there, and execute the following command:
<br>
<b>npm install</b>
<br>
The important thing to note here is that npm and ng commands have to be run in the same folder as the <b>package.json</b> file.
<br>
Alternatively, you can use the IDE terminal to do the same thing:
<br>
<div align="center">[[images/npm_install.png]]</div>
<br>
<b>Note</b>: If you have trouble executing the above command in the command line, right-click and open a Git bash, which you should already have at this point, and execute the command there.
<br><br>
If you are using the Ultimate version of the IntelliJ IDEA, it will automatically detect the Angular framework, and allow you to create the necessary configurations in just one click:
<br>
<div align="center">[[images/configure_angular.png]]</div>
<br>
This is convenient, as it allows you ro run the Frontend project directly from your IDE. If you are using the Community version however, you will have to run the Frontend project from a command line.

### Step 3 - Database
Now that the dependencies are solved for all of our modules, our application is ready to be launched, but we can't do that yet, as we don't have the database yet.
<br>
To create it, first launch the PgAdmin server (just search it in the Windows start menu and it should pop up). Connect to the Postgres server with the password you entered during the installation of Postgres. Open the Postgres server, right click on databases and choose create new.
<br>
In the name textbox enter name: <b>Aderdb</b>. Leave the rest as is. The overall configuration should look like this:
<br>
<div align="center">[[images/database_creation.png]]</div>
<br><br>
Now that we have a database to work with, we have to configure the Spring application to use it. Open the following file:
<br>
<b>[ADER_ROOT_PATH]/Backend/src/main/resources/application.properties</b>
<br>
You want to look for the line that says: <b>spring.datasource.password=</b> and change the password with the one you entered during the installation of Postgres. This is how it should look:
<br>
<div align="center">[[images/database_password.png]]</div>
<br>

### Step 4 - Launching
We are now ready to rock!
<br><br>
<b>Backend</b>
<br>
From your IDE, run the Backend module. It should create and validate the database schema as well as insert some test data. The server address is: `http://localhost:8080`.
<br><br>
<b>Frontend</b>
<br>
To launch the Frontend module, go to the same path as the **package.json** file (just like when you installed the dependencies) and execute the command:
<br>
`ng serve`
<br>
The application should start, and to access it, go to: `http://localhost:4200`
<br><br>
<b>API specs</b>
<br>
If you want to access the API specs, make a GET request to:
<br>
`http://localhost:8080/v2/api-docs`
<br>
It will return the full OpenAPI V2 spec of the backend application. You can then copy and visualize it using tools like: [Swagger Editor](https://editor.swagger.io/)
<br><br>
<b>Swagger</b>
<br>
Swagger is a tool used for visualizing and testing application endpoints. To access Swagger, launch the Backend module and go to:
<br>
`http://localhost:8080/swagger-ui.html`
<br>
If you want to send request to secured endpoints, you will have to authenticate. Click on the "Authorize" button on the main Swagger page. A window will pop up asking for credentials. Enter the username and password of the user you want to log in as. The client Id and secret will already be filled for you. For client credentials location, leave them in the authorization header. For scopes, select both: Read and Write and click Authorize. You are now able to send requests to secured endpoints.
<br>
Test account:
<br>
**Login:** dev@dev.com
<br>
**Password:** dev
<br><br>
<b>Spring boot admin</b>
<br>
To monitor the Backend application, you can launch the Admin module, which doesn't need any configuration. To access it, go to: `http://localhost:8081`. If asked for login, enter:
<br>
**Login:** admin
<br>
**Password:** admin
<br><br>
**Logs**
<br>
The project logs can be found in the root path of the project, in the "Logs" folder.