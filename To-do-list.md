1. Move db config out of the code. Make it easier to deploy to the product environment.(Accomplished.)
2. Build jenkins and review board for the project
3. Build bug track system for the project.
4. Move most of the common jars to tomcat lib to avoid too big War package.
5. Use Spring Security to handle session and login logout action.(Accomplished.)

Task accomplished.<br>
1. Use Spring data jpa to move db config to local storage, which is APP_CONFIG_PATH/security.properties.<br>
2. Implement basic error pages.<br>
3. Finish using spring security to handle security configuration.