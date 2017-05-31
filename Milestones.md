## Milestone 0 (February 12)
* **Project structure & Database setup**
* Project is based on [Try Django 1.8 Tutorial](https://www.youtube.com/watch?v=KsLHt3D_jsE&list=PLEsfXFp6DpzRcd-q4vR5qAgOZUuz8041S)
* Virtual environment ready
* Text editor is Sublime Text
* Files in .gitingnore not uploaded to git
* Instead of default sqlite, MySql installed and setup (but no benefit, later changed to sqlite in production)
* Bootstap templates makes front-end shine easily

## Milestone 1 (April 25)
* **User registration**
* Registration is handled by django.registration
* HTML blocks and templates prevents code repetition and provide readability
 
## Milestone 2 (May 11)
* **Serve static files from Amazon S3**
* Do not expose secret keys. (if upload to github, Amazon realizes it and sends warning)
* Tried reading secrets from another settings file, it is working but better alternative is to use environment variables 
* Now that images, css even javascripts loaded from amazon servers

## Milestone 3 (May 13)
* **Web page live First Time**
* Deployed using Heroku. Deployment done by git push to Heroku.
* Heroku provides free service up to a limit, it charges as you grow.
* Config Variables (environment variables) can be entered from Heroku user interface
* If aplication is not on the root of the git, Heroku can not determine python application. (Lost many hours)

## Milestone 4 (May 19)
* **Toss a Word**
* Twitter score calculation (total scores of words in each tweet) integrated to application.
* You can find word-score pairs in [afinn](http://www2.imm.dtu.dk/pubdb/views/publication_details.php?id=6010) list