### Work in Progress

- [ ] [StartSSL Free] als Alternative zu Comodo abklären.

#### Core Concepts ###

##### Functional Approach

Github issues should only be used for functional specifications describing larger functional or conceptual entities. Keep technical/design information sparse for developers and designers to explore, decide, and discuss themselves.

##### Granularity (Subtasks)

Github Issues is not the place to note down todo lists or single technical implementation steps. Please use your own tool of choice for this.

If functional specification needs more granularity or subtasks, use Github-flavored checklist. (Syntax: `* [ ] @assignee: Task`.)

##### Issue Titles

Keep issue titles as short as possible, i.e. about 3 to 8 words, and remove any contextual information and details. Team members scan the issue list regularly and the less words, the easier for everyone to recognize issues. Any information above ~40 characters should go in the issue’s body. Specifically:

* Use a full active sentence.
* Avoid Abbreviations.
* Use [Title Case](http://en.wikipedia.org/wiki/Title_case#Title_case) for the title and all headings.
* Change seldom and with caution, especially if an issue’s content did not change and team members are already working on it.

##### Assignee

To prevent [Diffusion of Responsibility](http://en.wikipedia.org/wiki/Diffusion_of_responsibility) every issue has an assignee fully accountable for the corresponding task. If the item has sub-items or dependencies for/to other team members, the assignee is responsible for getting them done. 


#### Commenting

* Try to begin every comment with an @-mention — again to limit [DR](http://en.wikipedia.org/wiki/Diffusion_of_responsibility).
* Keep it as short and precise as possible, and try to limit chatter.
* Only do not address someone directly if you have absolutely no clue who might know the answer.
* Avoid open questions; switch to IM, the coffee bar, or meeting rooms instead.
* Note down any decision taken elsewhere.
* Be nice.


#### Workflow & Labels

##### Full List

For easy setup here’s a complete list of labels for Github Issue queues. Please check on how to use them and which ones are exclusive further down.

Avoid label creep; in general an issue should not get more then 2-3 labels.

* Accessibility: Gray (`#ddd`)
* Answered: Dark Blue (`#00f`)
* Blocker: Black (`#000`)
* Bug: Black (`#000`)
* Concept: Gray (`#ddd`)
* Content: Gray (`#ddd`)
* Could: Yellow (`#fbca04`)
* Design: Gray (`#ddd`)
* Duplicate: Gray (`#ddd`)
* Deprecated: Gray (`#ddd`)
* Experiment: Gray (`#ddd`)
* Exploration: Gray (`#ddd`)
* Feature: Gray (`#ddd`)
* Follow Up: Red (`#b60205`)
* Has Feedback: Purple (`#e102d8`)
* Hotfix: Black (`#000`)
* Improvement: Gray (`#ddd`)
* In Progress: Mint (`#a8d695`)
* Management: Gray (`#ddd`)
* Moved: Gray (`#ddd`)
* Must: Red (`#b60205`)
* Needs Discussion: Purple (`#e102d8`)
* Needs Feedback: Purple (`#e102d8`)
* On Hold: Yellow (`#fbca04`)
* Question: Gray (`#ddd`)
* Retest: Dark Blue (`#00f`)
* Should: Orange (`#d93f0b`)
* Technology: Gray (`#ddd`)
* Test Failed: Red (`#b60205`)
* Test Finalized: Bright Green (`#0f0`)
* Test It: Dark Blue (`#00f`)
* Test Passed: Dark Green (`#009800`)
* Testing: Bright Blue (`#207de5`)
* Understood: Dark Green (`#009800`)
* Want: Gray (`#ddd`)
* Wont: Gray (`#ddd`)

##### Priorities (MoSCoW)

Priorities express the business value of the task described and follow the [MoSCoW method](http://en.wikipedia.org/wiki/MoSCoW_method). 

*Assignees* should try to **start with Must** issues, then go further down the queue from **Should** to **Could** to **Want**. However, if technical or conceptual dependencies suggest another order, feel free to do lower priorities first, but note the milestone won’t close before all **Must** issues close.

*Project managers* should balance out all issues of a milestone across the MoSCoW axis: If a milestone only has Must issues then you’re likely to miss its due date. If a milestone only has Could issues, then you might evaluate merging it with another one.

**Wont** issues are there to mark stuff that was or will be evaluated later, but should’t be touched in the given sprint/milestone. 

**Blocker** issues block execution of all other tasks in the queue and should be done as soon as possible.

**On Hold** issues have fallen out of the MoSCoW queue, because something questioned their priority.

* Must: Red
* Could: Yellow
* Should: Orange (`#ff80000`)
* Want: Gray (`#ddd`)
* Wont: Gray (`#ddd`)
* Blocker: Black
* On Hold: Yellow

These labels are exclusive, i.e. an issue should only have one of these assigned at the same time.

##### Categories

**Accessibility** issues are used for all tasks improving access to (visually) impaired users. **Bug** issues describe flaws or broken functionality implemented earlier. **Content** issues hold material needed for a milestone. If other issues rely on them they should get at least the same priority level.  **Concept** issues describe functionality in a very rough manner; the assignee is always the originator. Concept issues are mostly broken up into single functional specifications later on. **Design** issues are used for artwork needed for later implementation issues. **Experiment** describe functionality that might not make it into production builds. **Exploration** issues are only used for research that does not lead to clear results or products, and state how much time the assignee should spend. **Feature** describes new functionality.  **Hotfix** marks issues that go into a separate branch and might lead to immediate release. **Improvement** issues improve existing functionality. **Management** issues hold project management tasks. Issues describing lost functionality or reintroduction of a former bug are categorized as **Regression**. Issues labeled **Technology** are about implementation details only; there are no QA tests to run.

* Accessibility: Gray (`#ddd`)
* Bug: Black
* Concept: Gray (`#ddd`)
* Design: Gray (`#ddd`)
* Experiment: Gray (`#ddd`)
* Exploration: Gray (`#ddd`)
* Feature: Gray (`#ddd`)
* Hotfix: Black
* Improvement: Gray (`#ddd`)
* Management: Gray (`#ddd`)
* Regression: Black
* Technology: Gray (`#ddd`)

These labels are exclusive, i.e. an issue should only have one of these assigned.

##### Closed Categories

**Duplicate** marks closed issues that have a twin and should mention the twin as a comment. **Deprecated** issues were closed because functionality was replaced by something else in the meantime.

* Duplicate: Gray (`#ddd`)
* Deprecated: Gray (`#ddd`)

These issues are globally exclusive, i.e. no other label is allowed for these ones.

##### Issues Currently on Hold

If issues need discussion before getting implemented, they are marked with one of these labels:

* Has Feedback: Purple (`#e102d8 `)
* Needs Discussion: Purple (`#e102d8`)
* Needs Feedback: Purple (`#e102d8`)

These labels are exclusive, i.e. an issue should only have one of these assigned.

#### Concepts and Q&A

For Concept issues and Questions and Answers there’s a similar set of Labels and issue cycle as for Quality Assurance:

* Question: Gray (`#ddd`)
* Answered: Dark Blue (`#00f`)
* Follow Up: Red
* Understood: Dark Green (`#009800`)

As soon as the assignee has finished an issue, they add the label **Answered** and a comment @-mentioning the originator. The originator then checks if all concepts and/or answers are clear and either closes the issue with **Understood** or **Follow Up** @-mentioning the assignee in a comment about follow up questions, if appropriate. If **Understood** is applied, the issue gets closed.

##### Closing Issues

Only the project manager (or originator) should close issues to make sure concepts are waterproof and all questions are answered and understood.

#### Quality Assurance

##### Closing Issues

Only the project manager (or originator) should close issues to make sure they both fulfill the specification (functional acceptance), and hold up to iA’s quality standards (quality assurance).

##### Quality Assurance Workflow

As soon as the assignee has finished an issue and *tested it*, they add the label **Test It** and a comment @-mentioning the project manager (or originator). The project manager (or originator) then checks if functional specification is matched and either closes the issue with **Test Passed** or **Test failed** @-mentioning the assignee in a comment about test results, if appropriate. If **Test Passed** is applied, the issue gets closed.

##### Integration Testing

For projects with a lot of interdependent components we suggest doing a second integration testing cycle as soon as the milestone as a whole reaches completion, to ensure complementation of a later task did not break an earlier one.

When testing integration, all closed issues are re-evaluated and change from **Test passed** to **Test finalized** or **Test failed**. If integration tests fail, the corresponding the issues are **reopened** and assigned to the person responsible to fix it.

If an issue takes longer to test, it can be switched from **Test It** to **Testing**.

* Retest: Blue
* Test Failed: Red
* Test Finalized: Dark Green (`#009800`)
* Test It: Blue
* Test Passed: Green
* Testing: Blue

These labels are exclusive, i.e. an issue should only have one of these assigned.

#### Issue Templates

##### Feature

    ### Introduction
    
    [Provide some context with a possible reference to other issue(s) and external resources. Keep it one to two sentences.] 
    
    ### Functional Specification
    
    [Describe what the user should be able to accomplish with the feature, if possible with #### Step By Step Guide and #### Expected Behavior sections.]
    

##### Improvement

    ### Introduction
    
    [Describe the status quo and provide some context, with a possible reference to other issue(s). Keep it one to two sentences.] 
    
    ### Functional Specification
    
    [Describe what has to be changed, if feasible with #### Step By Step Guide and #### Expected Behavior sections.]
    

##### Bug Report

    ### Steps to Reproduce
    
    1. Open Writer Pro
    2. Open document below…
    
    ### Expected Result
    
    The document opens.
    
    ### Actual Behavior
    
    The app crashes with report below.
    
    ### Data
    
    ```markdown
    Test document.
    ```
    
    ### Occurrences
    
    Writer Pro for iPad and iPhone 1.0a1 (0310) running on iPad 3 with iOS 7.1b1.
