# Tentative Group A7 workflow

## 1. Populate Backlog
Github "issues" are created to document the project's high-level features in the form of User Stories (using the User Story template). 
Once created, these must be added to the Github "Project" called [SOEN-341 Project Backlog](https://github.com/halloweentown/SOEN341-W21-A7/projects/1), and placed into the [Product Backlog](https://github.com/halloweentown/SOEN341-W21-A7/projects/1#column-12693071) column.

## 2. Groom Backlog
User Stories are further developed, sized, and prioritized by the team and product owner. 
Large/Vague User Stories are broken down into multiple smaller stories.
***N.B.:*** A User Story is ready for DEV once the Functional Reqs, Non-Functional Reqs, Tasks and Acceptance Criteria are identified.

## 3. Choose Sprint Deliverables
User Stories that the team has decided will be **fully** complete and committed by the Sprint Deadline are moved into the [Current Sprint](https://github.com/halloweentown/SOEN341-W21-A7/projects/1#column-12704552) column.

## 4. PRE-DEV
Each team member selects ONE** User Story Card to work on, and must then:
- Assigns the Card to themself
- Moves the Card to the [In Progress](https://github.com/halloweentown/SOEN341-W21-A7/projects/1#column-12693072) column.
- Create a Branch for the feature, naming it accordingly. For example `[US-01]`

**Team members can't work on another User story until the current one is complete and merged into MAIN.

## 5. DEV (Properly)
- Ensure you are working with the most recent version of "main" by using **"Pull"** [Someone not in Elec please confirm this is correct?]
- Comment your code so that a JMSB student can understand it
- Commit/push changes to your branch each time you finish/step away from coding
- Create Documentation as you go

## 6. Complete User Story
**IFF** all Acceptance Criteria is complete;
- All Requirements met
- All Testing complete, passed, and documented
- Wiki and End User documentation updated
- Code respects style guide
- Initiate a **"Pull Request"** of your branch into `main` branch, ensuring it is linked to the issue (user story) in question. [See Here](https://docs.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword)

## 7. Code Review
Team members will review your code and documentation to ensure all Acceptance Criteria has been met.

`if (approved){`
`go to Step 8 }`

else{ return to Step 6 }

## 7. GO TO STEP 3