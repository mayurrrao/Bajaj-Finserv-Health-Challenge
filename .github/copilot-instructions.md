<!-- Use this file to provide workspace-specific custom instructions to Copilot. For more details, visit https://code.visualstudio.com/docs/copilot/copilot-customization#_use-a-githubcopilotinstructionsmd-file -->
# Bajaj Finserv Health - Spring Boot Webhook Project

## Project Overview
Spring Boot webhook project for Bajaj Finserv Health JAVA qualification challenge.

### Core Features
1. Sends POST request to generate webhook on startup
2. Solves SQL problem based on regNo (REG12347 - ends in 47, odd)  
3. Submits solution using access token

### Project Structure
- **WebhookApplication.java** - Main Spring Boot application
- **WebhookService.java** - Core business logic
- **WebhookRunner.java** - CommandLineRunner for startup execution
- **DTOs** - Request/response objects

### Implementation Details
- **API Endpoints**: 
  - Generate: `https://bfhldevapigw.healthrx.co.in/hiring/generateWebhook/JAVA`
  - Submit: `https://bfhldevapigw.healthrx.co.in/hiring/testWebhook/JAVA`
- **Registration Number**: REG12347 (ends in 47 - odd)
- **SQL Question**: Question 1 (Find highest salary not on 1st day)
- **Build**: Maven
- **JAR**: `target/webhook-project-0.0.1-SNAPSHOT.jar`

### Build Commands
```bash
mvn spring-boot:run
mvn clean package
java -jar target/webhook-project-0.0.1-SNAPSHOT.jar
```
	<!--
	Ensure that the previous step has been marked as completed.
	Call project setup tool with projectType parameter.
	Run scaffolding command to create project files and folders.
	Use '.' as the working directory.
	If no appropriate projectType is available, search documentation using available tools.
	Otherwise, create the project structure manually using available file creation tools.
	-->

- [ ] Customize the Project
	<!--
	Verify that all previous steps have been completed successfully and you have marked the step as completed.
	Develop a plan to modify codebase according to user requirements.
	Apply modifications using appropriate tools and user-provided references.
	Skip this step for "Hello World" projects.
	-->

- [ ] Install Required Extensions
	<!-- ONLY install extensions provided mentioned in the get_project_setup_info. Skip this step otherwise and mark as completed. -->

- [ ] Compile the Project
	<!--
	Verify that all previous steps have been completed.
	Install any missing dependencies.
	Run diagnostics and resolve any issues.
	Check for markdown files in project folder for relevant instructions on how to do this.
	-->

- [ ] Create and Run Task
	<!--
	Verify that all previous steps have been completed.
	Check https://code.visualstudio.com/docs/debugtest/tasks to determine if the project needs a task. If so, use the create_and_run_task to create and launch a task based on package.json, README.md, and project structure.
	Skip this step otherwise.
	 -->

- [ ] Launch the Project
	<!--
	Verify that all previous steps have been completed.
	Prompt user for debug mode, launch only if confirmed.
	 -->

- [ ] Ensure Documentation is Complete
	<!--
	Verify that all previous steps have been completed.
	Verify that README.md and the copilot-instructions.md file in the .github directory exists and contains current project information.
	Clean up the copilot-instructions.md file in the .github directory by removing all HTML comments.
	 -->
