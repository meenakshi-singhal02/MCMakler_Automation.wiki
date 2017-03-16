Welcome to the MCMakler_Automation wiki!


How to set up project:

Pre-requsite:
- Java
- Maven- Home and bin path should set under enviroment variables
- Cucumber plugin in eclipse


Steps:

- Download project from git and import it into eclipse.
- Run pom file: Right click on 'pom.xml' file present in project and run as 'Maven install'
- Run scenarios: Right click on 'runner.java'(file path: src/test/java/McProj/Mc) file present in project and run as 'junit'

This will run feature files.

Issues found in website:

- On advertisement edit page when user entering negative price, no warning appearing for 'invalid price'.
- On advertisement edit page when user entering negative rooms (i.e. -4) in Rooms text box, no warning appearing for 'invalid room'.
- Scenario 11 functionality is not working: As a user, when I create or edit an advertisement, I can press close the form by pressing escape.
- On advertisement edit page when user entering negative rooms, no warning appearing for 'invalid room' when entering wrong format.( i.e. ++3).
