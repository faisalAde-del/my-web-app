My Web App – Maven Web Application for Modern Business Workflows

**Overview**

This project is a simple but professional Java web application built with Spring Boot and Maven, designed to demonstrate a real-world development workflow.

It solves a common business challenge: how to build, secure, and package a web application that’s ready for professional DevOps pipelines.

**Key features include:**
	•	A basic web interface (JSP) to simulate real user interaction.
	•	REST endpoints: one public, one secured, to demonstrate authentication and authorization with Spring Security.
	•	Maven-based build for easy dependency management, packaging, and integration with CI/CD tools.

This project sets up the foundation for enterprise-ready workflows, including automated testing, artifact storage, and deployment.


**Why This Matters**

Businesses often face delays and inefficiencies because:
	•	Applications are not automated, requiring manual builds and deployments.
	•	Static code quality is not enforced before release.
	•	Artifact versioning and management are inconsistent.
	•	Secure endpoints and deployable packaging are overlooked in early projects.

This project tackles these issues by providing a clean, buildable, and secure Maven web app, ready for integration into a professional DevOps pipeline.

**What’s Included**
	•	Maven Web Application (my-web-app)
	•	Spring Boot Dependencies:
	•	spring-boot-starter-web – for building REST APIs and web pages.
	•	spring-boot-starter-security – to secure endpoints with basic authentication.
	•	spring-boot-starter-tomcat – for packaging the application as a WAR for deployment.
	•	Project Structure:
	•	src/main/java → Application code
	•	src/main/webapp → JSP front-end pages
	•	pom.xml → Maven build configuration
	•	Runnable JAR/WAR → Build locally with mvn clean package
