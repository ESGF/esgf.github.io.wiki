## Rules for managing Askbot

The Askbot instance is currently at http://esgf-web1.ceda.ac.uk/askbot.

### Guidance to user support staff

 - All ESGF Support staff should login with their ESGF OpenID where possible

 - All ESGF Support staff will be promoted to karma 50 so that they can do basic curating of the site.

 - Use your real name and add details to your profile.

 - Use Gravitars to add a photo of yourself


### Question workflow

 1. A user asks a question.

 2. ESGF staff regularly check the "unanswered" question page and notice new questions (also email notification should tell us).

 3. Answer a question or up-vote answers that look correct.

 4. Retag questions according to the Tagging Conventsions (see below)

 5. There are 3 ways of updating the question: Add a question comment, add a answer comment or add a new answer.  Use comments to clarrify or ask for clarification.  Use answers to suggest different solutions.

 6. Hopefully the user will "tick" the answer that solves their problem.  The issue is now regarded as closed.



### Taging

Users asking questions can choose which tags they use to classify the question.  Askbot's auto-complete feature helps keeping the number of tags reasonable by suggesting similar tags as you type.  However, there is still a tendancy for tags to become inconsistent.  The best solution to this is to regularly *retag* questions as they are reviewed by support staff.

#### Tagging Conventions

 - All tags are case-insensitive so don't worry about matching the case of accronyms.

 - Tags which map naturally to ESGF serach facets should be retaged as <facet>.<tag>.  E.g. "project.cordex" or "model.hadgem2-es"

 - Avoid terms that would not be meaningful to end users.  E.g. "web-fe" is meaningless to most users


| Tag          | Purpose and guidance                                                    |
|--------------|-------------------------------------------------------------------------|
| registration | Creating user accounts and registering for groups                       |
| search       | Search through the web interface                                        |
| search-api   | Search through the API                                                  |
| installation | Installing ESGF nodes.  Should be mainly covered on esgf-devel@llnl.gov |
| download     | All download methods                                                    |
| wget         | Download with wget                                                      |
| login        | All login methods                                                       |
| openid       | Login with OpenID and other uses of OpenIDs                             |

