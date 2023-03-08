# Table of contents
[Trunk-base strategy](#trunkstrategy)  
[Conventions](#conventions)  
[ - Branches](#branches)  
[ - Commits](#commits)  
[ - Pull Request](#pullrequest)  

***

<a name="trunkstrategy"/>  

# Trunk-base strategy
Trunk-Based Development is a branching strategy that emphasizes the frequent merging of code changes back to a single trunk branch (main), with minimal or short-lived feature branches. The goal is to integrate and deploy changes to production quickly. [See more](https://www.atlassian.com/continuous-delivery/continuous-integration/trunk-based-development)

 ![trunk-base development](https://reviewpad.com/_next/image?url=%2Fposts%2Fimages%2Fwebsite-stateoftheart%402x-1.png&w=1920&q=75)  

<a name="conventions"/> 

# Conventions

<a name="branches"/> 

## Branches
Short-lived branches are used for specific and time-bound tasks. To ensure consistency it's important to follow a naming convention: 

* **Prefix** the branch name with a category identifier:
  *  "bug/" for bug fixes
  *  "feat/" for new features
  *  "refactor/" for code refactoring.

* Use a **descriptive name** that provides more detail about the specific task being performed. For example:  
  *  "feat/user-authentication" 

* Separate words with **hyphens '-'** rather than underscores '_' or spaces ' '. 

* Keep branch names short  

<a name="commits"/>

## Commits
Commits provide a way to track changes, understand history, and collaborate effectively. To ensure consistency and clarity it's important to follow a set of conventions :

* The first line of your commit message should be a summary:
  * Keep this line to **50 characters** or less
  * Use **present tense verbs** to describe the changes

  For example: "Fix typo in README.md" or "Add user authentication functionality"

* (ask about this) Use the body to provide more detail, explain why the changes were necessary, how they were implemented, and any other relevant details.

* Each commit should focus on a single logical change. Avoid making multiple changes in a single commit, as this can make it difficult to track changes and understand the history of the branch or project.

<a name="pullrequest"/>  

## Pull Request

When creating a pull request it's important to provide a clear and concise title and description that helps reviewers understand the changes you've made and why they are necessary:

### Title:
  
* Title should be no longer than **50 characters** and should clearly describe the changes being made
* Use **imperative verbs** to indicate what the changes do, such as "Add", "Fix", or "Update".
* **Capitalize** the first word of the title and any proper nouns.

### Description:

* Use the description to explain why the changes are necessary. Provide context about the problem being solved, the impact it has on the project, and any other relevant details.

* Provide a summary of the changes made in the pull request, including any new features, bug fixes, or refactoring.

* If there are any known issues or limitations with the changes, describe them to help reviewers understand the potential impact of the changes and suggest improvements.

* Use bullet points or paragraphs to break up the text and make it easier to read.

* Link the Pull Request with its corresponding Ticket:  
 1. Create and save Pull Request
 2. Go to the Kanban view of the project
 3. Open the corresponding Ticket or card
 4. Go to option "Open in a new tab"  
  ![Open new tab](https://user-images.githubusercontent.com/48739137/223733289-39d3f03f-6911-4caa-a9cd-ff0be06ec452.png)
 5. Go to the "Development" section and search for the Pull Request  
  ![Search Pull Request](https://user-images.githubusercontent.com/48739137/223734026-85097f4c-12a7-416e-8d16-549f6fdc02b3.png)
