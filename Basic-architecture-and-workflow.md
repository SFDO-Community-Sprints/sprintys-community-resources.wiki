Tooling group at the 12/2/2021 mini sprint and proposed the following tooling and architecture.

## Key design considerations
- Simple easy, public submissions
- Simple, lightweight, minimal infrastructure to maintain
- one or two click review/publishing
- Easy to add/share maintenance 

## **Collection of Submissions**
Public facing google form - allowing submission of links/resources.

**Content Moderation**
Google form submissions are reviewed in the google sheet linked to the Google form.

## **Resources**
[This repo](https://github.com/contrafabulists-lessons/google-sheet-to-github-website#the-contrafabulists-website) is connected to [this site](https://contrafabulists-lessons.github.io/google-sheet-to-github-website/), which is the idea we want to replicate.

## **Information Flow**
- A member of the public fills out a simple form (Google form) with a solution, description, and link to where it is published. (If the solution is not already published somewhere, the form can direct people to "publish" the content in a Trailblazer Community post and then link to that post on the form. Or they could write a Google doc with public link sharing.)
- Form submission populates a spreadsheet with limited editors/moderators. 
- When a moderator has vetted the content, it will be pushed to a GitHub Site using javascript that creates a pull request. 
- When content is published to the Site there is also a post on a Trailblazer Community group (preferably via automation).
- Further discussion about a resource published on the site can be in that thread. (And there should be a note on the site that discussion about the resource should take place in the TBC post, with a link to that post.)
- Existence of that thread is also the place where resources could be marked as no longer relevant or in need of update.

## **Tooling Notes/Progress - 2/20/2022**
* Victor Nininger showed a Google Site that displays some columns from a Google Sheet and then is user filterable based on some of the columns. 
![image 1](https://user-images.githubusercontent.com/34921581/153501236-f0bc9a5a-80d6-47f0-b863-a8d5285adf8d.png)
![image 2](https://user-images.githubusercontent.com/34921581/153501239-ddc39e8f-f085-4782-854c-73eac1ecb3e3.png)
* The tooling team (aka Victor) is trying to build a proof of concept like this here: https://sites.google.com/view/resourcesandbestpractices/home
  - Post mini-sprint Update: Victor was able to mockup a Data Studio component - https://datastudio.google.com/u/0/reporting/a0399d74-734b-4671-b0e8-7302bbf2e8b0/page/4NalC and add that to the proof of concept - https://sites.google.com/view/resourcesandbestpractices/home
* This is a very easy setup. The "moderation" process could be as simple as approved moderators copying from the form results sheet onto the sheet that is published on the site. (Or the site could filter to only show rows that have a value in the "Approved for Publication" column.
* We also discussed getting the ability to rate submissions so that the more helpful/pertinent sort to the top. To open this to a wide community would probably require some authentication or the like, which is a big lift. But another option would be to have a column for "rating" on the spreadsheet. Then there could be a small circle of approved "raters." This would then allow for levels of engagement with this project, from widest to smallest:
  - Readers of the site
  - Submitters of content to the site
  - Raters of content
  - Approvers of new content
  - Members/contributors to the sprint group 
* When a new row is approved for publication, should be able to have Zapier automatically post about it to the Trailblazer Community
* It looks like the Google Site requires Google Data Studio or some other tool to display the filtered sheet the way we are working on.

### Next Steps
* DONE - Create google site proof of concept - https://sites.google.com/view/resourcesandbestpractices/home
* Review Google site proof of concept and determine pluses or minuses to each approach (Google sites vs GitHub pages) Determine the best approach for the tooling and if anything is a deal breaker for either solution
* DONE -  Cori to create a Site "owned" by Salesforce.org - https://sites.google.com/d/10u1uekKLkbOHZrdE_wWtbBQFej4IRSRj/p/1R8lm2ctOdXYOF8IAzHkDWfjwV8QsB6zz/edit

## Marketing & Sustainability
- Updates to the home page of the Wiki with our purpose, the working groups, the leadership team and calls to action. 
- Marketing timeline
* Drip campaign with little updates about our sprint results and increasing excitement/interest. 
* Leads up to a big launch with a blog announcing our goals with a CTA to submit resources. 
* Social media campaign with a CTA to share/spread the word. 
