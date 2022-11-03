# Sprint 10 October 2022: 
## Project Team & Accomplishments
[Detailed notes](https://docs.google.com/document/d/1u5P6rYhYPOurAn0MlTKTDcMvMXpqJo_VHakoGU2dz6c/edit#heading=h.uirpj21zz4yr)

## Group 1: Site Content
The goal of this group is to come up with paragraphs of copy for each page on the experience site. Text should be written outside of the site and then added in once fully prepped.
### Home Page
* Sprinty’s Community Resources
* Subheader: Nonprofit & education Salesforce resources — curated by the community, for the community
* Welcome to Sprinty’s Community Resources - a community-submitted list of resources for nonprofit, foundation and education users of Salesforce. 
* Use the Keyword and Content Area filters below to narrow down the results to find the most helpful resources. You can also click on the header to sort by Resource Type or Resource Name. To access a resource, click on the name in the Resource column.
* Have a great resource? Here is the form to[ Submit a Sprinty's List Resource](https://docs.google.com/forms/d/e/1FAIpQLSfWNfe-SwYT1kpup2pPL9dXx8hsIDXxPAjBYN1EpvJyEP-AQg/formResponse)

[How to use this site](https://sites.google.com/view/sprintyslist/how-to-use-this-site?authuser=0)

##### How to Use this Site
1. Use the Keyword and Content Area dropdown menus to filter and search.
1. Stay updated when new resources are added — join the Sprinty's List Trailblazer Community for announcements and conversations.
1. Check back often — this site is refreshed regularly

##### Contribute a Resource
* Visit our FAQ below!
* To add a resource, use[ the Submit a Sprinty's List Resource form](https://docs.google.com/forms/d/1rxMNS4-bzJG6Gjy10iN3Iw5bHI85NpIk27YMLMw53y8/edit?ts=623b79fd).
* Want to share a file or tip but don't have a URL?
*  Create a post on the Trailblazer Community (XXXXX) and copy the link into the Resource URL field on the Submit a Sprinty's List Resource Form!
* Once approved, your submission will appear on the Sprinty's List home page.

### About Page
* Sprinty and the name
    * Sprinty is the mascot of the Open Source Commons. He represents inclusivity, comradery, and a can-do attitude. We decided to name this page Sprinty’s Community Resources because of Sprinty’s important place in our community, and the story behind Sprinty’s first sprint. 
    * Sprinty’s First Sprint: Jace Bryan invited Sprinty to the Harvard sprint in (insert year) to show that the OSC sprints are a place that everyone is welcome, even a T-Rex. According to Jace, (Quote from Jace) 
    * You can grab a photo or a high five from Sprinty at any of the OSC sprints (link to calendar) as he cheers on the sprinters who are creating open source resources for non profits and higher ed organizations that use Salesforce to enable their mission. When you see Sprinty, remind your friends that if they have a resource to share or are looking for a resource for their project, to visit us here at Sprinty’s Community Resources! 
    * Grab photos of Sprinty for this page
* About OSC
The Salesforce.org Open Source Commons (OSC) program brings together mission-driven individuals like you to address the unique needs of the nonprofit, education, and philanthropic communities as they tackle the world’s biggest problems. The OSC provides you with the collaboration spaces, tools, training, and peer experience you need to make an impact. Through OSC, you’ll be empowered to contribute trusted, innovative, open-source solutions that serve the community at large. Salesforce.org hosts three two-day Community Sprint events a year and up to two one-day, project-specific Mini-Sprints each month. With so much going on, it can be hard to keep up. Stay in the loop by following the Open Source Commons & Community Sprints group in the Trailblazer Community. 
* [Trailblazer Community: Open Source Commons & Community Sprints](https://trailhead.salesforce.com/trailblazer-community/groups/0F94S000000GwVKSA0?tab=discussion&sort=LAST_MODIFIED_DATE_DESC)
* About the project, link to Wiki
Sprinty’s Community Resources was created to offer nonprofit staff and consultants in an easy, searchable repository of our community’s best tips, resources and use cases. The goal is to help Salesforce users and builders paint the possibilities of what they can do in their Salesforce org. Jodi Nemser-Abrahams is the leader of this project, alongside incredible volunteers from the community. If you have ever heard the words “we can’t possibly be the first ones to ever encounter this!” followed by “well... how do other organizations do it?” then this is the place to start researching.
* Contact us
Have questions or want to help with this project? Here’s the best way to get in touch:
Fill in links
#### Popular resources - What they are & links
* Blogs (MOST IMPORTANT)
* NPSP How-To Videos
* Trailhead
* Documentation
* .org popular groups on TBC
#### Submission form
* Add language - actual form will be a screen flow embedded on the page

## Group 2: Submission Form Screen Flow
This group is in charge of creating a screen flow for resource submission based off of the current submission form. (We acknowledge the form may (will?!)  need improvements/changes in the future. The goal of this group is to recreate the existing submission form AS IS.)
### Group Members
* Shira Rascoe
* Sean Williams
* Maida Rider
### Tasks:
* Recreate [current submission form](https://docs.google.com/forms/d/e/1FAIpQLSfWNfe-SwYT1kpup2pPL9dXx8hsIDXxPAjBYN1EpvJyEP-AQg/viewform) as screen flow
    * Submitter matches to contact based on email so that can be used to acknowledge frequent submitters!
* Better confirmation language to say what happens after submitted (when will be posted, etc) - could hand off to content group

### Notes:
* Submitter Name - Lookup relationship for Contact
    * Decision element? Existing or create new contact
* Need to add Multi-picklist component to the screen flow Additional resource
* If we want to make it look nice with the branding later, we can update fonts and colors of labels
    * Information [here](https://salesforcetime.com/2021/11/16/rich-field-labels-on-flow-screens/) and [here](https://forcepanda.wordpress.com/2020/02/18/how-to-style-standard-component-labels-in-flows/) 
* Add submitter date when creating the resource
* Will there be different record types?

### Next steps:
* Further testing of the flow! Check all the submission options (ex. other text fields)
    * We tested one existing contact and one new contact and both created a new resource with the correct contact associated with it
* Troubleshoot conditional visibility:
    * For multi-picklist fields - “other” text fields (Additional Content Areas Other and Products Other)
    * Content Area Other text field if “Other” is selected in the Content Area picklist 
* Add Submitter and Submitted Date fields to Resource page layout
* Add Resource lookup to Contact page layout
* Set a default user to run the flow
* Do we need an option for errors? What kind of error might happen? If so, should there be an error message screen?
* Add a way to submit another flow (possibly with [UnofficialSF flow button bar](https://unofficialsf.com/flow-button-bar-new-and-improved/))
* Ideally: Make the flow look nice! Font/style to match the experience site
## Group 3: Curation Process
The goal of this group is to think through logistics and build out the curation process. We have had a very limited discussion on this topic, so please talk through the logistics and feel that you have agency to make some decisions here - ie: use screen flow, list view, page layout, etc. Curators will be authenticated users.
### Group Members:
* John Kin
* Cheri Lovell
* Delilah Marto
* Tania Ortiz-Ashby
### Tasks:
* Decide if curation will be done on the Experience Site or in Salesforce (or both)
* If on Experience Site, customize the Curator Home page
* Building options:
    * Screen flow(s) to see resources and drill into individual resources to curate
    * List View of resources that need to be curated + screen flow to approve
    * List View of resources that need to be curated + edit record directly to approve or use quick action (if not in community)
    * Something else!
* Curation needs option to add notes about why the resource was given the Approval Status
* Resource needs to be updated with Approval Status, Approval Status Date, and Approved By (Approved By is a lookup to User)

### Notes:
Experience Site vs Salesforce
    * Experience Site would allow more users to be a part of the community (more scalable)
    * Would also be easier to process higher turnover with community licenses
Technical setup of the approval process (NOT guidelines for the approval process)

### Progress:
* Created a Draft Process for curation (see below)
* Created a **Curator Home** (New Page Variation) in Experience
    * Created a Curator audience and assigned to page
    * Added curator instructions
* Created **All Submissions**, **New Submissions**, **All Approved Submissions**, **All Denied Submissions** List Views in Salesforce
* Added a couple of “new resources” from the list provided to the group to test out list views, etc.
* Confirmed that on Sprinty’s Community Resources (experience page) not able to see the **Curator Home** when not logged in

## Contributors

Full Name            | Team Role     | Github Username                                    | Working Group? 
------------         | ------------- | -------------                                      |-------------   
Jodi Nemser-Abrahams | Group Leader | |
Rebecca Tasetano   | Group Leader |  | 
Libby Ziemelis   | Contributor   |                                                    | 
John Kin | Contributor | |
Catherine Zheng | Contributor |
Jana Walker | Contributor | |
Mark Jones | |