# Final Project Delivery Rubric

## Contributions (or team member will receive a 0)

- Each team members must make reasonable number of contributions to group project commit history between 11/23 & 12/7
    - Just a spelling update here or there is not considered a significant contribution
- Failure to be author of contributions towards the compilation below will result in a 0 for the final group project score

## Project Repos

Your group should have **FOUR** repositories:
- Business Requirements / UI Design
- Database Design & Implementation
- API Design & Implementation
- Web Design & Implementation

If your group has varied from these buckets, your group's focus remains on good organization and linkage.

NO WORK SHOULD BE "LOST" - ONLY UPDATED / TUNED. If the guideline below would "delete" a file, rename instead.

## Content / Task Expectations for the `Business Requirements / UI Design` Group Repository

This repository will contain the core of your project description, UI / UX user flows and wireframes.

### README & MVP

`README.md` in the root of the repository folder with:  

#### Project Information:
- [ ] Project Name *Optional* using wordmark
- [ ] Project Overview - one sentence summary
- [ ] Project Description - elaborates on overview
- [ ] Project Goals - 2-3 goals outlined based on project description
- [ ] Screenshots or video showing off the final app (may be duplicated from UI repo)

#### Project Composition: 
Link to each of the following. Along with your link, provide a one sentence summary about what the user will find there
- [ ] Presentation / Slide Show (upload PDF to repo)
- [ ] UI / UX design content
- [ ] Database design repository
- [ ] API repository
- [ ] Web Design repository

### UI / UX Design

If your final project is a massively different vision from your OG design, do go back to Figma and make some adjustments.  If your OG design is still your end game plan, leave it be. 

Remember - Mission, Vision, MVP

Create or update a `README.md` file in the repository: 
- [ ] Screenshots of your user flow(s), wireframe(s) and brand guide
    - Your Figma accounts are NOT permanent - take this moment to grab what you need / export files / upload screenshots
- [ ] User flow(s) and wireframe(s) with include descriptions to explain the associated action / interaction
- [ ] Brand guide
  - colorscheme
  - notes on tone or personality (1–2 bullet points)
- Optional
    - [ ] Iconography - https://fonts.google.com/icons - You can customize the icons to fit your style.
    - [ ] Wordmark

## Content / Task Expectations for the `Database Design & Implementation` Group Repository

Review any project feedback and double check all documentation / models / scripts are up to date with the current implementation.

DB Checklist:
- `[ ]` Content supporting DB is well organized
- `[ ]` Business queries formed into working SQL queries answerable by database
- `[ ]` docker-compose file properly starts Maria DB environment
- `[ ]` DB initialization script reflects physical model
- `[ ]` Physical Model reflects logical model
- `[ ]` Logical Model reflects conceptual model
- `[ ]` Conceptual Model is understandable

`README.md` in the root of the repository folder with:  
- [ ] Descriptive layout of contents
- [ ] Instructions on how to start DB with docker-compose / initialization script

## Content / Task Expectations for the `API Design & Implementation` Group Repository

Review any project feedback and double check all documentation is up to date with the current implementation.

API Checklist:
- `[ ]` Your Java service runs successfully
- `[ ]` Project has proper package-by-layer architecture with clearly named packages
- `[ ]` Classes, packages, methods, and variables follow Java coding standards
- `[ ]` Code is consistently formatted
- `[ ]` GET controller methods are created for one entity to find all, find by id, and find by search string
    - `[ ]` Honors: two entities with GET controller methods to find all, find by id, and find by search string  
- `[ ]` POST/PUT/DELETE controller methods are created for one or more entities 
- `[ ]` Polished Bruno collection(s) that support testing your implemented endpoints
- `[ ]` Updated API definitions document that *also* denotes what is currently implemented (keep this up to date as your team continues implementing pieces of the API)

`README.md` in the root of the repository folder with:  
  - [ ] required tools (Spring version, any other dependencies)
  - [ ] how to run API (which branch, point to database instructions, how to start application)
  - [ ] how to test with Bruno

## Content / Task Expectations for the `Web Design & Implementation` Group Repository

Here is the final checklist for items in your UI repository. 

UI Implementation:
- `[ ]` Application makes one or more HTTP GET requests. (READ) Data is successfully fetched and displayed.
- `[ ]` Application makes one or more HTTP POST requests. (CREATE) A reactive form can create and POST new items via the service.
- `[ ]` Application makes one or more HTTP DELETE requests. (DELETE) UI includes functionality to delete items, which calls the service.
- `[ ]` The UI list correctly refreshes after CREATE and DELETE operations.
- `[ ]` Good commit structure based on the completion of CRUD components.
- `[ ]` Application utilizes modern Angular control flow (@if, @for, @switch) for list rendering and conditional content display.
- `[ ]` Visual elements utilize attribute/style binding ([class], [style]) to dynamically update the appearance (e.g., color, visibility, size) of list items, buttons, or containers based on internal component or application state (e.g., error state, loading state, item quantity).

`README.md` in the root of the repository folder with:  
- `[ ]` required tools (Angular version, any other dependencies)
- `[ ]` how to run UI (which branch, point to API repo & instructions, how to start application)
- `[ ]` screenshot(s) or video clips of working state of application and one or two things it currently does (this should be something the user could also try)
