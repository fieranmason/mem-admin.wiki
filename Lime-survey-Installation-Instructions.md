# Lime Survey Installation Instructions

##Setup Lime Survey
1. Overview -> Add to Project -> Browse Catalogue
2. PHP -> PHP 7.0
3. Name - epic-lime-survey
4. Git repo -> https://github.com/LimeSurvey/LimeSurvey.git
5. Accept remaining default
6. Create

##Setup Storage
1. Overview -> Add to Project -> Browse Catalogue
2. Data Stores ->  MySQL persistent
3. Database Service Name -> epic-lime-survey-mysql *no underscores in service name
4. MySQL connection username -> epic_lime *no dashed in user name
5. Database Name -> lime
6. Accept remaining defaults
7. Create

##Configure
1. Wait for storage pod to scale
2. start installation
3. accept eula
4. accept installed packages
5. Database type: MySQL
6. Database location: epic-lime-survey-mysql
7. Get Password from open shift
8. Database name lime
9. Accept lime database and populate
10. Finish configuration