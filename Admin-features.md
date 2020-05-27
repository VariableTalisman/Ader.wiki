## Admin module
The admin module was created for monitoring the Backend application. Here is a list of features that it provides:
* Show health status
* Show details, like
* JVM & memory metrics
* micrometer.io metrics
* Datasource metrics
* Cache metrics
* Show build-info number
* Follow and download logfile
* View jvm system- & environment-properties
* View Spring Boot Configuration Properties
* Support for Spring Cloud's postable /env- &/refresh-endpoint
* Easy loglevel management
* Interact with JMX-beans
* View thread dump
* View http-traces
* View auditevents
* View http-endpoints
* View scheduled tasks
* View and delete active sessions (using spring-session)
* View Flyway / Liquibase database migrations
* Download heapdump
* Notification on status change (via e-mail, Slack, Hipchat, ...)
* Event journal of status changes (non persistent)
<br>
An attempt to customize Spring Boot Admin was made. For that, a new module was added to the project: Admin Custom UI. The custom view were written in Vue. Check out the following commits:
<ul>
  <li><a href="https://github.com/VariableTalisman/Ader/commit/c6067e7a61bed76baa8ea69f361638e58aef14a2">#1</a>
  <li><a href="https://github.com/VariableTalisman/Ader/commit/fd0604630cfc7a02844abb7b40e34bc4b4f156db">#2</a>
</ul>
<br>
<h2>Frontend module</h2>
The Frontend module also contains a set of privileges for the users that have the ADMIN role. ADMINS have access to an admin dashboard and routes for adding/removing categories and advertisement formats.