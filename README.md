# gradle-multi-project
# DevOps Mini Project – S.No.43  
### Build Multi-Project Gradle Builds with settings.gradle and Subproject Configurations

## Tools Used
- Eclipse IDE for Enterprise Java Developers
- Gradle 8+
- Java JDK 11

## Project Modules
1. **core** – contains utility functions  
2. **database** – depends on `core`  
3. **app** – runnable application that uses `core` and `database`

## How to Run (in Eclipse)
1. Right-click `mygradle` → Gradle → Refresh Gradle Project  
2. Right-click `app` → Run As → Gradle Task → select `run`  
3. Output:  

