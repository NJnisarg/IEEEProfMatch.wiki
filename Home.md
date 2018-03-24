# IEEEProfMatchBK Wiki
This wiki provides information about the IEEE ProfMatch Project's Backend system.

## The framework and environment used :
* The project uses a python as the primary backend language and environment. It uses the django framework as the main backend framework.
* The project uses MongoDB as a non-relational(Document) Data store

## Modules
This is the list of the currently present modules in the backend
1. The Auth Module
  *  Allows User registration
  *  Allows User login

2. The Student profile and details Module
  * Contains the student basic profile
  * Contains the student details forming his "Resume"

3. The professor profile and details Module
  * Contains the professor basic profile
  * Contains the requirements criteria for the professor


## Database structures
* The primary database used is MySQL (SQLite for testing)
* The Auth Module primarily uses the django's inbuilt _User_ model. The documentation to the model can be found here : https://docs.djangoproject.com/en/2.0/ref/contrib/auth/
* The Auth Module uses the _Group_ Model for grouping professor and students. The Group model has a ManyToMany Relationship with the User Model.
* The profile sections of student and professor uses this schema. Link : https://docs.google.com/document/d/10lKublsvd2gbv2S7khIb0yo3TPEKeO3ekOHpthwn7M0/edit?usp=sharing

## Services and APIs

### Services
* registration
* login
* studentBasic
* studentDetailed
* profBasic
* profDetailed

### API Endpoints
* registration
    * /AuthReg/register/student/
    * /AuthReg/register/prof/
* login
    * /Auth/login/
* studentBasic
    * /studentBasic/listCreate/
    * /studentBasic/crud/{username}/
* studentDetailed
    * /studentDetailed/listCreate/
    * /studentDetailed/crud/{username}/
* profBasic
    * /profBasic/listCreate/
    * /profBasic/crud/{username}/
* profDetailed
    * /profDetailed/listCreate/
    * /profDetailed/crud/{username}/
* studentList
    * /studentList/get/{username}/

### API Documentation
*  The link to docs is : https://docs.google.com/document/d/1kXibFvo9-eD9C8Mg2mUrqlxHBz_uNynpie_7juKoHaA/edit?usp=sharing