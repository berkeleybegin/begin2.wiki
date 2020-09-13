# Content Creation Workflow

[The CMS currently exists here](https://festive-euler-7b8047.netlify.app/admin). If you do not have access to this, but believe that you should, please email me at `arushisomani@berkeley.edu`.

## About the CMS
The Begin CMS, or Content Management System, is a UI interface to edit the information displayed on the website without needing any technical skills. The following data is stored in the CMS:
- Articles and News Posts
- Events
- Resources
- Opportunities
- Courses

All of these have certain attributes that are required to be filled out to correctly push the new object onto our repository. 

### Adding Articles and News Posts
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