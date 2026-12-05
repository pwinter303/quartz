---
title: Programming
tags: []
category: Computer
subcategory: Programming & Databases
publish: true
---
## Tutorials

### Good Sites for Tutorials

- [TechDiaries](https://www.techiediaries.com)

### Specific Tutorials

- [React PHP](https://www.techiediaries.com/php-react-rest-api-crud-tutorial/)
- [JWT Authentication Angular and Laravel](https://www.toptal.com/web/cookie-free-authentication-with-json-web-tokens-an-example-in-laravel-and-angularjs)

## Version Control

- Tools for Versioning\...
  - Git\... think this is the best\...
- Repositories
  - AWS CodeCommit: Private.. Started Using this in 2021\.... SEE THE GIT COMMANDS BELOW\...
  - GitHub\... used this in the past\... but it's public.. could people just copy your code?

## Front End Frameworks

- [Angular vs Vue vs React](https://www.reddit.com/r/laravel/comments/9nrz6c/the_famous_debate_angular_vue_or_react/) - Lots of votes for Vue and React..

## API and BackEnd Frameworks

- [PipeDream](https://pipedream.com/) Allows you to set a temp endpoint, and make calls to it, then it captures the request
- [Swagger](https://swagger.io) Tools for designing, developing, testing APIs
- SoapUI: allows calls to APIs
- [Raml](https://raml.org/)Tools for designing, developing, testing APIs
- [Great Article on Rest APIs](https://www.smashingmagazine.com/2018/01/understanding-using-rest-api/) Smashing Magazine
- PHP Rest API Frameworks
  - What to look for: PHP7 support, Oauth2, Hiring Jobs, Ease of Learning, Companies that Use It, Performance
  - Lumen
  - Slim: This was highest rated in places; but others said it's too lightweight
  - Symphony
  - Guzzle
  - Laravel
  - Epiphany
  - Frapi
  - [Really good slides describing best practices for rest api, goes hand in hand with Todo Done in Laravel](https://speakerdeck.com/akuzemchak/simple-api-development-with-laravel?slide=52) [Laravel ToDo in GitHub](https://github.com/akuzemchak/laracon-todo-api)
  - [5 Lightweight Frameworks](https://nordicapis.com/5-lightweight-php-frameworks-build-rest-apis/) [Top 8 Rest APIs](https://www.phpflow.com/php/restful-api-frameworks-for-php/) [Rest API Frameworks](http://davss.com/tech/php-rest-api-frameworks/) [Frameworks for Restful API](https://www.slant.co/topics/6956/~php-frameworks-for-building-a-restful-api)

## Eclipse

- Download eclipse for EE Java, then do PDT install, then do Spring Tools 4 install
- Good step by step for creating Maven Project: [Link](https://www.programmergate.com/create-web-project-using-maven-eclipse/)
- [Install TomCat in eclipse](https://www.programmergate.com/setup-tomcat-eclipse/)

## R

- Tutorials:
  - [Good Stock Ticker Examples](https://rstudio-pubs-static.s3.amazonaws.com/78839_afca73ae18194eaf8f1b86d399dde969.html) They use Data Frames instead of XTS but still helpful
- Cheat Sheets
  - [XTS](https://s3.amazonaws.com/assets.datacamp.com/blog_assets/xts_Cheat_Sheet_R.pdf) - This is excellent
- Installing packages
  - get into R (terminal: R)
  - install.packages(\"XXXXX\") replace XXX with name of the actual package. note it is install.packages (PLURAL!)
- Rstudio
  - Installed RStudio 1.1.383 - Ubuntu 16.04+/Debian 9+ (64-bit) (since linux Mint 18 is based on Ubuntu 16.04) Download from [Here](https://www.rstudio.com/products/rstudio/download/#download)
- Convert xts (time series) to data frame and keep the index as a separate column (use this to convert stock quotes to data frames)
  - dfQuote = data.frame(date=index(VTI), coredata(VTI))
    - In the above VTI is the stock quote XTS object that is created when getSymbols(\"VTI\") is run. dfQuote is the new data frame
- Useful R commands
  - head() to see the beginning of object/data frame etc with headings
- stockStuff\... useful commands
  - yearlyReturn(VTI) - produces list of yearly returnings using the XTS (time series) VTI (obtained via getSymbols(\"VTI\"). also dailyReturn and WeeklyReturn and monthly Return

## Authorization - Open Authentication (OAuth)

- [JWT instead of PHP Sessions](https://coderwall.com/p/8wrxfw/goodbye-php-sessions-hello-json-web-tokens)
- [JWT in PHP](https://phpclicks.com/php-token-based-authentication/#comment-122) poor grammar but does a good job of explaining how JWT are created, sent to client, stored, and sent back with each request and validated\... Good overview
- [satellizer](https://github.com/sahat/satellizer) Library that allows OAuth to google, facebook, twitter and 1/2 dozen other providers. Works with Angular
- [Article](https://www.toptal.com/angular-js/facebook-login-angularjs-app-satellizer) explaining how to implement Satellizer. Has Python back-end but it's a good article
- [Great Overview](https://www.toptal.com/web/cookie-free-authentication-with-json-web-tokens-an-example-in-laravel-and-angularjs) of JSON WebTokens and OAuth
- [Very Detailed Tutorial](https://hackhands.com/building-instagram-clone-angularjs-satellizer-nodejs-mongodb/) I think it's from the author of satellizer. Covers Angular NodeJS, MongoDB with Instagram example
- Stack Overflow [LINK](https://stackoverflow.com/questions/15104682/how-to-get-user-email-with-google-access-token) that shows how to get the user profile given the Access Token\... This worked for me.
- [Google Identity](https://developers.google.com/identity/protocols/OpenIDConnect) A lot of useful information.
- [Google Credentials Page](https://console.developers.google.com/apis/credentials)
- [Good Google Resource](https://developers.google.com/identity/sign-in/web/backend-auth) Describes how to use Google Library, How to call google web service to validate id_token (aka JWT returned with Access Token Response from Google)

## [[Laravel]]

## [[Python]]

## JetBrains

- PhpStorm and WebStorm are great development IDEs
- [License Info](https://gist.github.com/me7media/3a7017e0a86f22c8f463774f41e2af34) Gist was removed for DCMA violation
- OLD: License server (used to activate your copy): [github](https://gist.github.com/andrei0807/a0e7e4f22d6f3d42c88d489a7d303771)

## Other IDEs

- [VS Code](https://code.visualstudio.com/) or Visual Studio (not the same as Microsoft's Visual Studio\... this gets recommended a lot

## stock prices

- sources for historical stock prices via API
  - [alphavantage](https://www.alphavantage.co/documentation/) This looks like the best
  - [quandl](https://blog.quandl.com/api-for-stock-data) Looks like it's \$49/MO!
  - [xignite](https://www.xignite.com/product/historical-stock-prices#/DeveloperResources/request/GetGlobalHistoricalQuotesAsOf) Looks good. Pay as you go\... Usage based
- [How to Draw TrendLines](https://dailypriceaction.com/forex-beginners/how-to-draw-trend-lines)
- [Python Technical Stock Analysis Library](https://github.com/bukosabino/ta) Creates all sorts of charts, MACD, K, etc
- [Documentation for above](https://technical-analysis-library-in-python.readthedocs.io/en/latest/ta.html#trend-indicators)

## Google Maps

- [[Google Maps]] Wiki page that is specific to Google Maps
- [Angular Google Maps Example](http://www.honobono-life.info/wpeng/google-maps-for-angularjs-directions-servicev2-0-7/) Use this. Make sure you get the most recent version. I ran into a lot of problems with the older version and new Angular files
- bower install angular-google-maps
- bower install underscore

## BASIC Git/Github/CodeCommit Commands

- `git init` set up git in the folder
- git add origin/remote\... `git remote add origin `[`https://git-codecommit.us-east-1.amazonaws.com/v1/repos/stocktechnicalanalysis`](https://git-codecommit.us-east-1.amazonaws.com/v1/repos/stocktechnicalanalysis) get repository from CodeCommit on AWS
- enable credential storage in this folder `git config credential.helper store` after doing this\... when you enter credentials in future steps.. it'll save them..
- pull source code from code commit: `git pull origin master`. You will be prompted to enter userID and Password for the repository\... since you enabled credential storage they will be stored.
- `git status` (must be executed from within a folder that is a git repository). Shows if files have changed.
- `git add *.py` adds all the Python files to what will be committed
- `git commit -m "type your commit message here......"`. puts your changes into your local repo\.... which will then be pushed to the remote repository
- `git push` pushes all the committed changes to the remote repository (which is set up in config\... for example, will push to AWS code commit, or github

## Advanced Git/Github/CodeCommit Commands

- Once a project is forked. You can clone it to your local repository. Two ways to do this: 1) if you're on a Mac or Windows, you can select Clone dropdown on github and say: Open in Desktop (it'll walk you through the steps) or 2) on linux or command line in Mac/Windows:

<!-- -->

    git clone https://github.com/libgit2/libgit2

Execute this from the parent directory of where you want the repository created. This will clone libgit2 which will create a folder/directory called libgit2 in the folder you are in\... Cloning brings down all the versions of the repository.

- git commit puts your changes into your local repo
- git push sends your changes to the remote location
- git add filename (this adds your changes)
- git commit (not this will bring you into editor where you enter the description of the commit). Once that's done and you save the file. then run git commit again to actually commit the changes
- git push -a (push all the change to the remote repository)
- fork a project, means make a copy of it. (You can fork a project on github.com) This allows you to make changes without affecting the original project. If you make a change that you think would benefit the original project, you submit a pull request\... and if the original project owner likes it, they'll pull your fix into their project

## Git/Github

- Occassionally, webStorm will get confused and think there's nothing to commit to github. I've used these directions to fix it: [Here](https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/)

## wget

- command/library for getting web pages. Works on Windows and Linux.
- used this to extract pages from knowledge base
- able to hook into NTLM (authentication on a web site using your windows credentials\... where a user doesnt have to enter credentials)
- command used:
  - wget -O outputFileName.txt \--http-user=mercer\\\\myADUserName \--http-password=myADUserPWD \--no-check-certificate <https://ccad-qai.mercer.com/AgentDesktopServices/api/KBArticle?ArticleName=>

## Webstorm Tips and Tricks

- Command (or Control) and click on function to navigate to it!
- Alt Command (or Cntrl) and left arrow to go back to where you were\.... right arrow to go forward
- Alt Command (or Cntrl) N - navigate to symbol.. which basically allows you to search the whole project for a variable or function
- Go into HTML eg index.html and do debug\... then edit html and see the changes applied real time (requires jetbrain extension in chrome)

## Deploying

- see notes in the folder of the project: C:\\Users\\paul-winter\\WebSites\\todo\\app\\.deployment_notes

## 1and1

- cant connect to database at /tmp/ blah blah\... make sure php is using the 1and1 database server and NOT localhost

## Java

- To get the command prompt to use the most recent JRE
  - Update path statement (my computer, properties, environment variables) to include the JRE directory that holds the java.exe that you want to use. ex C:\\Program Files\\Java\\jre1.6.0\\bin

## SAS

- Concatenate Strings: name = fName \|\| ',' \|\| lName;

## Apache

- httpd.conf
  - mac: /etc/apache2/
  - Settings:
    - 

## Apache, PHP, MySQL on Win7

- Call to undefined function mysqli_connect() \<\-- Make sure extensions (mysql, mysqli) are uncommented in php.ini. ALSO.. make sure the extension directory in the same file is correct

## AWS

- Upload using Filezilla SFTP [Click](http://stackoverflow.com/questions/16744863/connect-to-amazon-ec2-file-directory-using-filezilla-and-sftp)
- When you cant find your instance or it looks like its been deleted.. check the region\... [Click](http://forgetfulprogrammer.wordpress.com/2013/07/16/ec2-instance-suddenly-missing-in-aws-console/)

## Migrating Bower to Yarn

- Good article: [Migration](https://itnext.io/bower-to-yarn-migration-simple-steps-2a5ad0c43281).. Covers installation of yarn and bower-away modules and steps to migrate

## Create Project Using Existing GitHub Project

- in webstorm: select checkout from vcs option\... provide github credentials
- then cd into the directory containing your project and
  - bower update this will install the bower components using data in bower.json
  - sudo npm update this will install the npm packages using the data in package.json
- mysql\> source createTables.sql or whatever the file is with the ddl to create the tables.. must be in the correct folder when you log into mysql
- create soft link for apache sudo ln -s /home/paul-winter/WebstormProjects/todo/app/ /var/www/html/todo
- create config.php file (if needed) this holds database credentials and is not stored on github (for obvious reasons)
- create user in mysql: grant select, insert, update, delete on db508430361.\* to 'dbo508430361'@'localhost' identified by 'pass123'
- download phpass and put in bower.. once downloaded: tar -zxvf phpass-0.3.tar.gz -C \~/WebstormProjects/todo/app/bower_components/
- download stripe (php) [Click for File](https://code.stripe.com/stripe-php-latest.tar.gz) and put in bower (see tar command above)
- grant access to read and execute\... chmod -R 755 \~/WebstormProjects/todo/app/bower_components/
- toastr should be installed as part of 'bower update'.. but if not: bower install toastr \--save
- see deployment_notes.txt in the project for other installs
- test it in the browser: localhost/todo

## NPM

- Module not found\... when you use the -g option the modules get installed globally (not local - local means in your project folder)\... in order to use a globally installed module, you have to link to it\... do this by going into your project folder and then
      npm link nightmare

  where nightmare is the module you want to use\.... must be done for each module you want to use in your project (if they were installed globally).
- In general it's recommended to install modules locally this allows different projects to use different versions.

## Grunt Items

- I used this command to fix some strange \"UNMET DEPENDENCY\" errors
  - rm -rf node_modules && npm cache clean && npm i
  - It was run from within the project folder
- Image names are not updated in css. See [see htanjo post for fix](https://github.com/yeoman/grunt-usemin/issues/242)
- Installing Grunt: (got details [Here](http://stackoverflow.com/questions/13925916/fatal-error-unable-to-find-local-grunt))
  - npm install -g grunt-cli
  - npm ini (this will prompt you for input\... most you can just leave as the default). At the end the Package.JSON will be generated which will be used in the next step
  - npm install grunt (this will install all the dependencies)
- Explanation of the package.json dependencies. See [this](http://stackoverflow.com/questions/25109172/update-grunt-dev-dependencies)
  - example \"\*\" means get the latest. I did this with grunt (since it was grabbing an old version) and it upgraded it, and all the related plugins
- This is a great article on how NPM and Grunt and JSHINT work
  - [Read Article NOW](http://www.codereadability.com/jshint-with-grunt/)
- Here is the recommended approach for updating packages\... Scroll down to the TLDR section [Link](http://stackoverflow.com/questions/16073603/how-do-i-update-each-dependency-in-package-json-to-the-latest-version)
  - Do this (based on the link above)
    - npm outdated+npm update+npm shrinkwrap
    - or.. for older version of npm: npm-check-updates package + npm shrinkwrap
  - I did this BUT.. I would do the one above (this also came from the link above)
    - npm install -g npm-check-updates
    - npm-check-updates -u
    - npm install

## Creating a Fresh/Pristine Angular Deploy

- from CMD prompt or terminal
- to scaffold out a project: mkdir newprojectfolder then: cd newprojectfolder then: yo angular
  - if you get error on libjpeg (see above instruction in the installation section)
- put these in a file and run it:

<!-- -->

    call npm install karma-jasmine --save-dev 
    call bower install toastr --save
    call npm install karma-firefox-launcher --save-dev 
    call npm install karma-chrome-launcher --save-dev
    call npm install grunt-google-cdn --save-dev

    call yo angular:view import
    call yo angular:view login
    call yo angular:view register
    call yo angular:view settings
    call yo angular:view todolist

    call yo angular:controller acctdetail
    call yo angular:controller batches
    call yo angular:controller authenticate
    call yo angular:controller todogroups
    call yo angular:controller todos
    call yo angular:controller uploader

    call yo angular:factory authentication
    call yo angular:factory todofactory

- run grunt test if you get an error about chrome not installed\... change karma.conf.js to Firefox
- Copy from another project\...or install in the bower folder: phpass, stripe-php,
- Download these files\... store them in a folder under app and then add links to index.html to point to the files
  - <http://blueimp.github.com/jQuery-File-Upload/js/vendor/jquery.ui.widget.js>
  - <http://blueimp.github.com/jQuery-File-Upload/js/jquery.fileupload.js>
- Add to index.html:
  - Under stylesheet section: <link rel="stylesheet" href="bower_components/toastr/toastr.css">
  - Under javascript section:
  - Add sitespecific to index.html

<!-- -->

- Stuff I dont do anymore:
  - then install angular ui: bower install angular-bootstrap
    - once done you need to add this to index: \<script src=\"bower_components/angular-bootstrap/ui-bootstrap-tpls.min.js\"\>\</script\>

## Yeoman Angular Project Setup and Commands\.... This is OLD and I dont use it

- yo angular:route myroute
- see this link for a list of all commands: [link](https://github.com/yeoman/generator-angular)
- To Add Grunt\.... In WebStorm\... Terminall.. .Do \"npm install\"
- To Setup the GruntServe in WebStorm:
  - Select RUN, CONFIG, + (to add config), Node.js. Enter this in the javascript file
    - C:\\Users\\paul-winter\\AppData\\Roaming\\npm\\node_modules\\grunt-cli\\bin\\grunt
    - then put thi in teh application parameters line: serve
  - Full Details: [Link](http://stackoverflow.com/questions/17043484/grunt-debugging-from-webstorm)
- Project Setup..
- Remove main.css from index.html file
- When publishing project to github certain files/folders are ignored based on the gitignore config. For example, bower_components is skipped. This means when you scaffold a project on one computer, publish to github and then clone the project on to a 2nd computer, bower_components and other files will be missing.
  - If you run these commands on the project directory on the 2nd computer it will fix it:
  - bower install angular
  - npm install
  - sudo npm install -g grunt
- Jasmine: npm install karma-jasmine \--save-dev
- npm install karma-firefox-launcher \--save-dev
- bower install toastr \--save
- yo angular:controller thenameofmycontroller
- yo angular:view xyz
- yo angular:factory xyz

## Installing YeoMan

- Upgrading NODE/NPM: [See Here](https://github.com/npm/npm/wiki/Troubleshooting#upgrading-on-windows)
- npm install -g grunt-cli bower yo generator-karma generator-angular
- I ran into errors and ended up doing this: [NPM Windows Upgrade Package](https://www.npmjs.com/package/npm-windows-upgrade) it's from Microsoft\... Fixed the problem

## Installing YeoMan on Win7

- Use Windows PowerShell - IMPORTANT - Run As Administrator
- IMPORTANT\... run this from command prompt (prior to running above): git config \--global url.\"<https://>\".insteadOf <git://>
  - found the above at: [Link](http://stackoverflow.com/questions/15669091/bower-install-using-only-https/15684898#15684898)
  - The above is needed because: Some offices (ex Mercer) don't allow access to <git://>\* the above substitutes <https://> whenever <git://> is found
- 
- npm install -g yo (BETTER YET\... SEE Installing YeoMan section in this wiki)
- npm install -g generator-angular (BETTER YET\... SEE Installing YeoMan section in this wiki)
- yo angular
- I received an error: libjpeg-62.dll pre-build test failed while running yo angular\.... seems this happens for all new projects..
  - based on info in this post [link](https://github.com/gruntjs/grunt-contrib-imagemin/issues/109)\... I ran:
  - npm install jpegtran-bin@0.2.0
  - npm install
  - I still get this error so doubtful the above really did anything\....

## Setting Up MacPro for Development - 2018

### WebStorm

- Download WebStorm from JetBrains [Here](https://www.jetbrains.com/webstorm/?fromMenu)

- Download Java JDK 11 (from Oracle) [Oracle Download](https://www.oracle.com/technetwork/java/javase/downloads/jdk11-downloads-5066655.html) get dmg file

- Double click the java dmg file from downloads folder

- In MyBooks\\SharedDocs\\WebStorm - find the file jb-hack-tool-v1.1.0.tar - unzip it back to the downloads folder\... navigate to the downloads folder (in terminal). navigate to unzipped folder (jb-hack-tool-v1.1.0) and run

- ./jb-hack-tool.sh -s /Applications/WebStorm.app

- Once it's complete, start WebStorm and use the license file provided by the command above (typically: <https://jetbrains.license-server.tk>)

- [WebSite with Instructions](https://jetbrains.license-server.tk/#/) used this for the above install..

### Other Stuff

- Install xCode from AppStore
- Git [Download Here](https://git-scm.com/download)

## Installing WebStorm, YeoMan and Stuff on Linux

- THIS NEEDED TO BE REORGANIZED into STEP by STEP directions.
- FOLLOW THESE DIRECTIONS: [DIRECTIONS](http://stackoverflow.com/questions/16151018/npm-throws-error-without-sudo) See: [This Fix](http://stackoverflow.com/questions/16904658/node-version-manager-install-nvm-command-not-found) if you're getting nvm command not found. Search for 'source'
- Then follow these steps: [Yeoman Install](http://yeoman.io/)
- Install GIT (via GUI package manager)
- npm install -g bower (NOTE: NO SUDO\... sudo is NOT required if you followed the steps above)
- npm install grunt-karma karma karma-phantomjs-launcher karma-jasmine jasmine-core phantomjs-prebuilt \--save-dev
- npm install karma-firefox-launcher \--save-dev \<\-\-- may not be needed
- Then follow these steps: [Instructions](https://github.com/yeoman/generator-angular)
- That's it.. if you get an EAAC (sp?) error when running yo angular \<project name\>\.... try this: sudo chown -R \$USER:\$GROUP \~/.npm
  - I messed up my linux mint install in April 2016 by following the steps below.. above fixed it.
- sudo add-apt-repository ppa:chris-lea/node.js
- sudo apt-get update
  - 2016-04-07 on Linux Mint got error regarding chrome and 32 bit. Fixed by doing: [This](https://www.reddit.com/r/chrome/comments/48oje6/linux_how_to_fix_failed_to_fetch)
- sudo npm install -g npm
- sudo npm install -g grunt-cli bower yo generator-karma generator-angular
- sudo apt-get install nodejs -y
- THESE ARE OLD AND WERE REPLACED BY LINE ABOVE.. It has to be done in a single line or you'll get 'dependency not met errors'
  - sudo npm install -g yo
  - sudo npm install -g generator-angular
- sudo apt-get install git-core
- THIS IS ONLY NEEDED IF WEBSTORM DOES NOT WORK: Sun JDK [GreatWriteup](http://www.wikihow.com/Install-Oracle-Java-JDK-on-Ubuntu-Linux)
- Download Webstorm from JetStorm\... Get version 7.0.3. Key Information:
  - Name:Accipiter
  - Key:

<!-- -->

    56724-12042010
    00001OYXQbLmsBLAnKuUjJLrAfHPRo
    qeibSHG"yVAd4djoOwXcyMeAUwaikM
    bLlzWhifheaR"g3SqHtqXL!P0inP9g

## Selenium Documentation

- Although this is Python Selenium\... It also works with Perl
- [Selenium - The Basics](https://selenium-python.readthedocs.io/navigating.html)
- [Selenium - Locating Elements](https://selenium-python.readthedocs.io/locating-elements.html)
- [Getting Around The Die on find_element](https://github.com/teodesian/Selenium-Remote-Driver/issues/96) when doing find_element if it is not found the script dies\... This article provides several ways to get around it.
- [Perl Selenium Remote Driver Documentation](https://github.com/teodesian/Selenium-Remote-Driver/wiki) on GitHub.. Useful Examples

## Selenium Screen Scraper

- Install Selenium Remote Driver (see below)
- Simple script to get a page that uses JavaScript to load the main content

``\
`use Selenium::Remote::Driver;`\
`use Selenium::Chrome;`\
`my $driver = Selenium::Chrome->new;`\
`$ticker = "MA";`\
`$myURL = "https://finance.yahoo.com/quote/" . $ticker . "/analysts?p=" . $ticker;`\
`print "this is the myURL $myURL \n";`\
`$driver->get($myURL);`\
`$driver->maximize_window();`\
`$driver->pause(10000);  # 10 second delay`\
`$content = $driver->get_page_source();`\
`$fileName = $ticker . '-Analyst.html';`\
`print "this is the fileName $fileName \n";`\
`open (my $fh, ">", $fileName) or die "could not open $fileName \n";`\
`binmode($fh, ":utf8");`\
`print $fh $content; `\
`close $fh;`\
`$driver->quit();`

- Proxy: Not sure if this can be used with the Chrome Driver
  - my \$driver = Selenium::Remote::Driver-\>new('proxy' =\> {'proxyType' =\> 'manual', 'httpProxy' =\> 'myproxy.com:1234'});

## Selenium Newer Install

- \[<https://metacpan.org/pod/Selenium>::Remote::Driver#Without-Standalone-Server Link to Site\]
- Linux: CPAN (sometimes sudo CPAN is needed). MAC: sudo su then: cpan
- install Selenium::Remote::Driver
- install Selenium::Chrome this makes it possible to run selenium chrome without the selenium server. Msg will probably say its up to date. I think the first install also installed this
- [See This Post](http://blog.danielgempesaw.com/post/116904872811/seleniumremotedriver025-now-with-slightly) which describes how to do the setup of Selenium::Chrome and how to specify the binary

## Selenium Install

- [Selenium Chromedriver Install](https://tecadmin.net/setup-selenium-chromedriver-on-ubuntu/) this seems VERY thorough
- I used the above 9/10/2018 and it got it working on the T430 Linux Laptop

## chromedriver

- this is used by selenium
- CHROMEDRIVER NOTES: the executable/binary is located here: /opt/local/bin/chromedriver
- chromedriver downloads here: <https://sites.google.com/a/chromium.org/chromedriver/downloads>
- see what version is running: chromedriver -version
- to install a new version. download MAC64 version. Unizip. rename executable: sudo mv /opt/local/bin/chromedriver /opt/local/bin/chromedriver-OLD2
- then move the downloaded version to the run location: mv \~/Downloads/chromedriver /opt/local/bin/chromedriver
- if you try and run the script and the chrome browser opens a new instance and then crashes\... you probably need to upgrade. This fixed it in Feb 2017
- Linux:
  - navigate to /usr/bin
        cd /usr/bin/
  - rename existing:
        sudo mv chromedriver chromedriver-OLD1
  - navigate to the downloads page [chromedriver downloads](https://sites.google.com/a/chromium.org/chromedriver/downloads), download and unzip the file to downloads directory
  - move file
        sudo mv ~/Downloads/chromedriver /usr/bin/

## Selenium OLD

- FireFox addon - allows record and playback, also allows you to save test case as HTML or Perl and execute remotely
  - Download is called Selenium IDE. Get it here: [http://seleniumhq.org/download/ Click](http://seleniumhq.org/download/_Click "http://seleniumhq.org/download/ Click")

<!-- -->

- Remote Control - allows you run test cases externally either from command prompt using Perl or Java
  - Download is called Selenium RC. Get it here: [http://seleniumhq.org/download/ Click](http://seleniumhq.org/download/_Click "http://seleniumhq.org/download/ Click")
  - Java 1.6 is a requirement
  - Once downloaded
  - Perl - Run PPM from command prompt and install the following packages:
    - test-www-selenium
    - test-pod
    - test-simple
    - test-exception
    - test-mock-lwp
    - test-mockobject

<!-- -->

- how it works\....
  - record test case in the firefox IDE\.... replay it in the IDE and verify it works
  - save the test case to your computer add the extension .html
  - create another file with the extension .html that is your suite of test cases
    - example: (this is called suite.html)
      - <table >

      - <tr>
        <td>

        Overall Tests

        </td>
        </tr>

      - <tr>
        <td>

        \<a href=\"C:\\Documents and Settings\\paul-winter\\My Documents\\Selenium/DYC-Login.html\"\>TEST CASE A Login\</a\>

        </td>
        </tr>

      - <tr>
        <td>

        \<a href=\"C:\\Documents and Settings\\paul-winter\\My Documents\\Selenium/DYC-Add-Event.html\"\>TEST CASE B Add Event\</a\>

        </td>
        </tr>

      - </table>
  - create bat file that will run the suite of test cases
    - java -jar \"C:\\Documents and Settings\\paul-winter\\My Documents\\My Downloads\\selenium-remote-control-1.0.1-dist\\selenium-remote-control-1.0.1\\selenium-server-1.0.1\\selenium-server.jar\" -multiwindow -htmlSuite \"\*iexplore\" \"<http://www.duxburyyachtclub.org>\" \"C:\\Documents and Settings\\paul-winter\\My Documents\\Selenium\\suite.html\" \"C:\\Documents and Settings\\paul-winter\\My Documents\\Selenium\\results.html\"

## Angular and SEO

- [[Search Engine Optimization "WikiLink"|WikiLink]]

## DYC Web Site

- Used Tamper Data to identify the fields that must be populated to login
- Created a perl Mechanize script to login in the site

<!-- -->

- URL=<http://www.duxburyyachtclub.org/default.aspx?p=EditEventOverview&ssid=154512&EventID=0&Date=12/8/2009&nomp=1&ShowFooter=0&nonav=1&nomodresize=true>

<!-- -->

- I THINK to post the data\.... post the form in Firefox AFTER enabling the Tamper Data
- View post data in tamper data\... the data could be encoded
- Select one of the POST items in the main window of Tamper Data
- In the lower section there is POSTDATA entry.. Right click it and say VIEW DETAILS

<!-- -->

- Using iMacro this is the field name:
  - TAG POS=1 TYPE=INPUT:TEXT FORM=NAME:defaultnetform ATTR=ID:masterPageUC_MasterPage999999_txtEventTitle CONTENT=MyTitle1

## Prototype

- The \$F() and \$(formname).serialize() will only work if each of the form elements has both a name and an id
- Similar to above, the formname in the \<form\> tag must be specified with id= .If all you have is name= it will not work
- When using a target in the html to put your response. make sure it is not within the form being submitted. I ran into problems when I did this mistake. What happens is\... if you put a new form within the target area.. it will not be recognized.
- 

## PHP

- `sudo update-alternatives --config php`. Show PHP versions running on computer and select which one should be used
- `sudo yum install php73-imap` install extension/module for a specific version of php (in this case 7.3)
- Session data - found cases where session data was saving one minute and then it stopped. Found that session was setup to save in users files and the browser had the cookies setting turned off.
- Uncaught Error: Class 'DOMDocument' not found. Must install the DOM Extension
  - sudo apt-get install php-dom
  - Restart apache. LinuxMint: sudo /etc/init.d/apache2 restart
- PHP Package Manager [Composer](https://getcomposer.org/doc/)
- NOTE: install it in the APP folder of your project
  - Installing: curl -sS <https://getcomposer.org/installer> \| php
  - Using: php composer.phar require guzzlehttp/guzzle:\~6.0
    - Above adds dependency for guzzleHttp version 6
  - php composer.phar install
    - This installs all the packages in the composer.json file
  - See: [Basic Usage](https://getcomposer.org/doc/01-basic-usage.md)

## Perl

### MISC

- Reading a CSV file that was created on the MAC\... Put this right before the read/\<while\>: \$/ = \"\\r\";

### One Liners

- Convert Mac EOL to DOS: perl -pi.bak -e 's/\\015/\\015\\012/g' AAPL.txt

### Install Using PPM

- Used this on Windows\... may also work on Linux
- From Command prompt: PPM OR from Windows Start select: Perl Package Manager. It is VERY slow
- This will start dialog box
- There are three icons under the menu bar. Make sure the first one is clicked (this is Show All Packages)
- enter name of the package, find it, right mouse and select INSTALL
- Apply changes (arrow icon)

### Mechanize - Getting it to work with logins

- Install TAMPER DATA extension in Firefox
- Navigate to the page you want to use (eg - schwab login page)
- Start Tamper Data, enter the information on the web page and press button
- Tamper data will capture all of the form fields that are populated
- Setup script.. \$mech-\>submit_form and make sure all the fields that you found with tamper data are setup properly

### CPAN

- Upgrade ALL Installed Modules
  - cpan upgrade /(.\*)/

### CPAN Local Install

- I like this because it doesn't require sudo/root\... used this on Macbook Pro: 12/2019
- go here and download local::lib (left hand side under tools): \[<https://metacpan.org/pod/local>::lib#The_bootstrapping_technique click\]
- untar it and put it in any folder
- open terminal and navigate into the folder that was untared (eg: local-lib-1.000)
- perl Makefile.PL \--bootstrap
- if you get an error about xcrun not available or incorrect\... it means xcode command line is needed: in terminal: xcode-select \--install
- after running perl Makefile.PL \--bootstrap and getting good install:
- make test && make install
- then run this to add the path to your bash script: echo 'eval \"\$(perl -I\$HOME/perl5/lib/perl5 -Mlocal::lib)\"' \>\>\~/.bashrc
- once above is done\... to install LWP module: perl -MCPAN -Mlocal::lib -e 'CPAN::install(LWP)'

### CPAN Module - Used this on Hardy Heron

- Steps needed to get CPAN installed and working correctly

`   # apt-get update`\
`   # apt-get install build-essential`\
`   # apt-get install libssl-dev`\
`   # apt-get install libc6-dev`\
`   # apt-get install perl`\
`   # sudo perl -MCPAN -e shell   (website didnt recommend sudo but I was getting errors without it)`

- Now on the CPAN shell:

`   cpan> o conf init (This will create the config file for CPAN)`\
`   cpan> o conf commit`\
`   cpan> install Bundle::CPAN`\
`   cpan> exit `

- (Say YES to every dependencies.)
- Once all of the above is done you can install modules by\.... You can install the module you need now with the command:
- cpan\> install MODULE::NAME
- cpan\> exit

### Using CPAN to install Modules on Linux

- sudo cpan (from command prompt)
- i /selenium/ (or whatever your module is that you need)\... NOTE: space between i and /xxxx/
- cpan will locate modules and give you a list eg WWW::Selenium
- install WWW::Selenium

### Alternative to CPAN (for installing perl modules on linux)

- - find package on CPAN and download
  - Extract to temporary folder
  - Navigate to the folder
  - type perl Makefile.PL
  - type make
  - type make test
  - type sudo make install
  - These instructions are typically in the readme.txt file
  - If you run into problems is typically because the module requires another one that must be installed first

### Modules I Installed

- From CPAN
- cpan\> install Pod::Simple \<\-- Needed for Date Manip
- cpan\> install Test::Pod \<\-- Needed for Date Manip
- cpan\> install Test::Coverage \<\-- Needed for Date Manip
- cpan\> install Regexp::Common \<\-- Needed for QuoteHist
- cpan\> install Finance::QuoteHist::Yahoo
- cpan\> install Date::Manip
- cpan\> install Crypt::SSLeay
- cpan\> install Text::CSV
- cpan\> install WWW::Selenium
- cpan\> install WWW::FreeProxyListsCom \<\-\-- Needed for StockTA.pl\... Had to install using force \"force install WWW::FreeProxyListsCom\" because a handful of tests were failing
- On MAC: Install DBI, Install DBD::mysql .. will probably get errors.. follow directions in the MAC section of: [CPAN Web](http://search.cpan.org/~capttofu/DBD-mysql/lib/DBD/mysql/INSTALL.pod#Mac_OS_X)\... NOTE: do not include the VERSION numbers\...
  - for example: perl Makefile.PL \--mysql_config=/usr/local/mysql-5.6.16-osx10.7-x86_64/bin/mysql_config should be: perl Makefile.PL \--mysql_config=/usr/local/mysql/bin/mysql_config
  - this is because the mysql has a sym link tot he actual version
  - IF YOU GET AN ERROR ON THE MAC IN A NEW COMMAND PROMPT RUN THIS: export DYLD_LIBRARY_PATH=\$DYLD_LIBRARY_PATH:/usr/local/mysql/lib
    - Added above to .bash_profile and now its no longer necessary to do the export when starting a new terminal window
- libmysqlclient
  - run sudo aptitude search libmysqlclient determine the correct version then\...
  - sudo apt-get install libmysqlclient15-dev in this example 15 was the most recent version
- Mysql - NOTE - libmysqlclient must be installed first or you get an error - 'mysql_config' not found\....Tried to install Mysql via cpan but got error 'cannot connect using pwinter password equals NO'\... to get around this I went to \~/.cpan/build/DBD (etc find the mysql folder)\... and ran perl Makefile.PL with \--testpassword=mypassword option (mypassword is replaced with the actual password) also used the \--testdb=stocks (since the default is test database which I don't have). Once that runs then\...
  - make
  - make test
  - make install
  - NOTE - all must be run with sudo

### If Perl Gives you a \"Bad Interpreter\" Error

- Its probably because the file has windows carriage returns \\r
- Use the head command to show the first line of the file
- head -1 macos.pl \| od -c

### Cool One Liner To Remove Windows Carriage Returns from a Script

- perl -i -ple 's/\\r/\\n/g' macos.pl

## Stripping New Lines from Windows Files on Linux

- To Strip NewLine characters on linux from a file that was created on windows use s/\\r//g
- Just to be safe you can issue s/\\r//g and s/\\n//g

## AppleScript

- Move File
  - tell application \"Finder\"
  - move file \"Macintosh HD:Users:xx:Documents:img.jpg\" to \"Macintosh HD:Users:xx:Documents:State:\" with replacing
  - end tell

## mySQL

- [[Mysql_Commands_and_Tips#Commands Commands]]
