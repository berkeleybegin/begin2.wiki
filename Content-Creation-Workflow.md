[The CMS currently exists here](https://festive-euler-7b8047.netlify.app/admin). If you do not have access to this, but believe that you should, please email me at `arushisomani@berkeley.edu`.

# About the CMS
The Begin CMS, or Content Management System, is a UI interface to edit the information displayed on the website without needing any technical skills. The following data is stored in the CMS:
- Articles and News Posts
- Events
- Resources
- Opportunities
- Courses

All of these have certain attributes that are required to be filled out to correctly push the new object onto our repository. 

## Adding Articles and News Posts
Currently, we only put on our website posts from other, outer sources. 

To add an article directly, go to `RSS Posts` in the navbar and click the `New RSS Post` button. Then, fill out the following attributes:
- `id`: Generate a universally unique ID from [this online generator](https://www.uuidgenerator.net/version4)
- `feedkey`: A all-lower-case name for the publication that wrote this article. First, check in `RSS Configs` if the content creator is in there. If it is, get the key from their file there and use it in the article.
- `title`, `url`, `author`, `excerpt`: Self-explanatory.

To add a link to an RSS feed (please make sure that you use an RSS feed!), go to `RSS Configs` and click the `New RSS Config` button. Then, fill out the following attributes:
- `title`: Name of the publication
- `feedkey`: short name of the publication that will show up on the selection bar on the website
- `url`: Link of the RSS feed

If your RSS feed's articles don't show up in a couple of days, please email me! (`arushisomani@berkeley.edu`).

## Adding Events

To add an event directly, go to `Events` in the navbar and click the `New Event` button. Then, fill out the following attributes:
- `id`: Generate a universally unique ID from [this online generator](https://www.uuidgenerator.net/version4)
- `title`, `url`, `description`: Self-explanatory.
- `Page`: Name of the organization that is hosting this event
- `Date`: When is the event?
- `Location`: If the event is at any location, add the name of that location. If the event is online, add "Online" as the location.

We are not currently automating events. **Please do not edit the `Event Configs`**

## Adding Resources

To add a resource, go to `IRD Resources` and click the `New IRD Resource` button. Then, fill out the following attributes:
- `id`: Generate a universally unique ID from [this online generator](https://www.uuidgenerator.net/version4)
- `title`, `url`, `description`: Self-explanatory.
- `tags`: Whatever you'd like to have the Resource fall under on the webpage. _Note that simply adding a tag does not display the tag on the website. If you want a tag added to the website, contact me (`arushisomani@berkeley.edu)._ 

Here are the tags currently being used on the website –– should you use any one of these, the resource will be visible on the website: Mentoring, Education & Awareness, Funding & Grants, Networks, Student Groups, Fellowships & Scholarships, Competitions, Accelerators & Incubators, Training & Support, New Venture Education

## Opportunities

To add an opportunity, go to `Opportunities`, and click the `Add Opportunity` button. Then, fill out the following attributes:
- `title`, `url`, `organization`, `description` 