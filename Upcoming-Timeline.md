## The Upcoming outline for summer 2018 (May to july)
### Starting from approximately May 5, 2018
* Setup the server in AWS and continuous integration for the repo.
    * Most probably use Elastic Beanstalk for deployment and Travis CI for Continuous integration
* Apply the keyword matching to all the fields.
    * Currently only limited fields are supported for matching purpose.
    * With this module, all the fields available in the professor and student profile schemas will be used for calculating the overlap between the professor requirements and student profiles.
    * This might involve creating/generating some data before hand like a list of keywords, institutes and organizations that will be used by students and professors while filling out the profile and requirements sections.
    * The frontend should be able to fetch these lists in form of autofill dropdowns.
* Apply the weightage based ranking algorithm completely.
    * The complete implementation of the algorithm described in the document called "Algorithm design" linked in the homepage of the wiki. This shall go hand in hand with the implementation of the above mentioned 2nd point.
* Move to a more intelligent overlap calculation for the score creation, using more sophisticated data analysis.
    * Trying to move from a deterministic keyword/requirement match to a more flexible overlap based matching method.This will require collect more data and forming relations and how close the objects of the data are.
    * Example trying to form a list of keywords for the areas of interest and map a closeness parameter for those words.
    * More thinking needs to go in this area. Not figured out completely.
* Continue to tweak the algorithm. Maybe include features of clustering and feedback.
    * In this stage, we can change the ranking methodof the algorithm. Also changes to the dataset can be made.
    * This is not a really defined area. Maybe some type of learning algorithm can be applied to track the efficieny of the ranking algorithm based on some feedback system.
#### Note : Upto 1.5 week per feature is the intended work timeline.
