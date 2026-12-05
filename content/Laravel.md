---
title: Laravel
tags: []
category: Computer
subcategory: Programming & Databases
publish: true
---
### Cool Add Ons

- `composer require barryvdh/laravel-debugbar --dev` Laravel Debug Bar\.... VERY HANDY\... installed in 2022\...

### Which Laravel Version

- cd into your project folder/directory
- `php artisan --version`

### Version Control / Git / CodeCommit(AWS)

- in PHPStorm, select VCS and select git
- Go to [AWS Code Commit](https://us-east-1.console.aws.amazon.com/codesuite/codecommit/repositories?region=us-east-1) and create repository
- in code commit.. copy https url
- in PHPStorm, git menu.. select Manage Remotes\... add remote and paste the https url
- In PHPStorm, git menu\... select commit\... select \"unversioned files\" (at the top)\... enter commit msg (eg: initial commit)\... press commit\... this will take 3-5 minutes\... it'll ask if you want to review the code analysis\... just press commit\... once the commit is done.. then do push to push all the code to CodeCommit (AWS)

### 2022 Setting Up New Project

- DO THIS!!!

- [THESE DIRECTIONS WORKED!!!!!!](https://laravel.com/docs/8.x/starter-kits#laravel-breeze-installation) This web page isn't that great but the instructions below worked!

- `composer create-project laravel/laravel movies_and_shows 8.*`

- `cd movies_and_shows/`

- go into .env\... change database to movies_and_shows and supply the password for root

- `php artisan migrate` create database/tables\.... you have to create the schema in workbench\... eg: movies_and_shows

- `composer require laravel/breeze:1.9.2` I THINK THIS IS THE TRICK\.... LETTING LARAVEL PICK THE BEST OPTION DOES NOT WORK

- `php artisan breeze:install react`

- `npm install`

- `npm run dev`

- `php artisan serve`

- 

  ------------------------------------------------------------------------

- 

  ------------------------------------------------------------------------

- 

  ------------------------------------------------------------------------

- NOTE: Works great with Laravel 9\... but that requires PHP8\... which I can't run on AWS\.....

- I got it L8 to work with Breeze\... but the CSS isn't working\.... ???

- OPTIONS\.... Upgrade AWS to AMI Linux 2\... which allows PHP8 to be installed\... or get Laravel 8 to work?????

- [laravel 8 breeze instructions](https://laravel.com/docs/8.x/starter-kits#laravel-breeze-installation)

- 

  ------------------------------------------------------------------------

- 

  ------------------------------------------------------------------------

- 

  ------------------------------------------------------------------------

- Latest and greatest info\.... Consolidated a lot of info from below.. and lessons learned\...

- see \"Mac\" on this wiki\... uninstalled Node, Composer and others\... and then reinstalled using homebrew

- cd into Projects folder on MBP. then install Laravel and create project directory: `composer create-project laravel/laravel movies_and_shows 8.*` used 8.\* to install version 8 of Laravel\... Since Version 9 requires PHP8\... and can't seem to get PHP8 on my old AWS Linux version\...

- `cd movies_and_shows` get into app folder and start the web server: `php artisan serve`

- `composer require laravel/breeze:* --dev` add Laravel Breeze \"composer require laravel/breeze \--dev\" is the standard\... but that throws an error since it's looking for Laravel 9\.....(and I installed 8).. by adding :\* it looks for available versions and installs the best (I THINK)

- `php artisan breeze:install`. install breeze\.... this works with L8
  - `php artisan breeze:install react`. install breeze/react This does NOT work with 8 (although the above documentation says it should

- `npm run dev`

- change database name in the .env file\... also provide the root pwd\.... NOTE: I think it's better to create an account for this application, set it up in mysql and use that in the .env folder

- `php artisan migrate` run migration to create the database/tables

- `npm install`

- `npm run dev` this will build the code and start Vite\... which I think is an automated build\.... so that whenever a file is changed.. it auto builds the application

- `php artisan serve` you do this in a separate tab from \"npm run dev\" which continues to run watching for changed files\.... php artisan serve will start a web server and tell you which URL to access it\.... at this point\... you can see a dashboard.. and it should have Login & Register in the upper right\... and you can go in and actually register and log in to the application\...

- At this point\... Laravel, Breeze (Login, Registration), React, Tailwindcss have been installed and everything is built\... database has been created\... initial tables (for login/registration) have been created\.... All of these steps took about 5 minutes!

- At this point\... refer to the sections below for creating Models, etc\.... Also see [Laravel Bootcamp](https://bootcamp.laravel.com/inertia/installation) for excellent overview

### Tutorials/Info

- [LaraCasts Laravel 6 from Scratch](https://laracasts.com/series/laravel-6-from-scratch/episodes/6?autoplay=true)
- [Laravel Tips](https://github.com/LaravelDaily/laravel-tips) TONS of good information
- [Laravel Best Practices](https://github.com/alexeymezenin/laravel-best-practices)

### Considerations

- [Authentication: UI vs Jetstream vs Fortify vs Breeze](https://blog.codecourse.com/laravel-authentication-ui-vs-jetstream-vs-fortify-vs-breeze/) Yikes!
- I tried Tailwind\... HATE IT
- Tailwind CSS vs Bootstrap\.... Sounds like Laravel 8 comes with Tailwind embedded in it and it may be tough to remove
- [Installing Bootstrap](https://www.itsolutionstuff.com/post/laravel-8-install-bootstrap-example-tutorialexample.html)
- [Sweet Alerts](https://sweetalert.js.org/guides/)

### Bootstrap

- See considerations section for step by step\...
- For bootstrap icons\... (must be installed separately from bootstrap) `npm i bootstrap-icons` run this in your project.. this will install bootstrap-icon in your node module directory
- in /resources/sass/app.scss\... add:

<!-- -->

    // Bootstrap-icons
    @import '~bootstrap-icons/font/bootstrap-icons.css';

- then run `npm run dev` this will compile all the css and jss and output them into the /public/ folder based on what is in: webpack.mix.js

### Getting Started

- Install Laravel
- Config & Environement File\... Set this up first to connect to the database
- Migrations: do this next to create the tables
- Routes
- Controllers
- Views
- [This is a really good overview of Laravel and the key components with good examples](https://stackify.com/laravel-eloquent-tutorial/) It's created by someone trying to sell software, so there are pop-ups\... but worth it.
- Tailwinds CSS install - see section below\....

### Tailwinds

- [Installing Tailwind CSS](https://laravel.com/docs/8.x/mix#tailwindcss)

- Hit: Error: PostCSS plugin tailwindcss requires PostCSS 8

- Very confusing since 8.2.2 was installed\..... but it turns out that it is laravel mix that screws it up [This Website Fixed it](https://dev.to/robertobutti/how-to-install-tailwind-css-2-with-laravel-8-4bom).. Did the below

- npm install tailwindcss@latest postcss@latest autoprefixer@latest laravel-mix@6.0.0-beta.14

### Install on Shuttle XPC

- Linux
- [Install Composer on Ubuntu](https://tecadmin.net/how-to-install-php-composer-on-ubuntu-20-04/)

### Mac Monterrey / PHP

- Upgraded MacBook Pro to Monterrey\... This removed php since Mac OS no longer includes php\...
- installed php (See MAC section of this wiki on how to install php)
- after install php artisan command gave all sorts of errors about php deprecated [stackoverflow](https://stackoverflow.com/questions/65218631/laravel-app-stopped-working-after-upgrading-to-php-8) followed these steps of upgrading composer.json and then running composer update

### Install on Mac

- 2021-01:
      composer create-project laravel/laravel stockTechnicalAnalysis 8.*

  . Did this to install larvel 8.\* (latest version) in the stockTechnicalAnalysis folder within \~/Projects\.... Once this was done I could cd into that folder and run:

      php artisan serve

  and go to: <http://127.0.0.1:8000/> in the browser and see Laravel running version 8.5
- Looked at Homestead (Laravel VM) but it required several apps that each cost \$79; ended up doing Docker..
- [Composer](https://getcomposer.org/download/) . [Use This to install Composer](http://www.lakshman.com.np/install-composer-mac/) also see this since the last step in previous sets up an alias and I think that causes problems [See Here](https://laracasts.com/discuss/channels/general-discussion/sh-composer-command-not-found)
  - mv /usr/local/bin/composer.phar /usr/local/bin/composer
  - alias composer=\"php /usr/local/bin/composer\"
  - After doing above I was able to create a new project: laravel new stockQuoteTracker
- Installing Laravel\... Lynda.com recommends installing laravel in the project folder\..... in the example below chapter-01 is the project folder. create-project is the \"action\" and that tells composer to create a project. laravel/laravel is the path to the framework (Not sure what that really means). \--prefer-dist tells composer to use files from the current distribution that was downloaded.
- composer create-project \--prefer-dist laravel/laravel chapter-01
  - NOT SURE IF THIS SHOULD BE DONE\..... composer global require laravel/installer
- [Docker](https://hub.docker.com/editions/community/docker-ce-desktop-mac)
- [PHPdocker.io](https://phpdocker.io/) select the attributes (mysql) name project, download
- Extract, copy to folder
- [Mac OSX Laravel Not Found](https://stackoverflow.com/questions/26376516/laravel-php-command-not-found)

### After Installing

- NOTE\.... see Valet below\... that eliminates the need to do: php artisan serve
- cd to the project folder
- then to start the laravel web server:
      php artisan serve

### Valet

- eliminates the need to do php artisan serve
- [follow these steps](https://laravel.com/docs/8.x/valet) basically install it\... then go to a folder that contains all your projects and do
      valet park

  and this will allow valet to recognize all the projects in the browser by adding .test For example: <http://stocktechnicalanalysis.test/>

### Initial Deployment

- What I ended up doing\....
  - git was already installed on AWS EC2
  - signed up for AWS CodeCommit, created repository stocktechnicaldesign, generated credentials
  - in PhpStorm\... set up remote repository and pointed it at AWS CodeCommit
  - did commit and push in PhpStorm which pushed all the code to AWS CodeCommit
  - installed composer on AWS EC2
  - create directory in /var/www/html/ and then cd into it
  - do git init\.... `git init`
  - get into CodeCommit and get the link to the repository
  - git add origin\... `git remote add origin `[`https://git-codecommit.us-east-1.amazonaws.com/v1/repos/stocktechnicalanalysis`](https://git-codecommit.us-east-1.amazonaws.com/v1/repos/stocktechnicalanalysis)
  - enable credential storage in this folder `git config credential.helper store`
  - pull source code from code commit: `git pull origin master`. You will be prompted to enter userID and Password for the repository\... since you enabled credential storage they will be stored.
  - `chown -R apache:apache stockTechnicalAnalysis` changed owner and group to apache\... you'll get permission error if it's set to ec2-user\... I DON'T KNOW IF THIS IS RIGHT\.... I think it should be ec2-user so the \"composer\" steps below work correctly\.....
  - Copy .env from one of the other production installs
  - `composer update` Do NOT forget this\... This seems to figure out which versions of all the packages can be supported\... Eg: I was using PHP 8.1 on my Mac where all the development was done\... On prod server PHP is 8.0.. which I initially tried to run the step below (composer install \...) I got a bunch of errors\.... then I ran composer update it and it figured out all the version to install
  - `composer install --no-dev --optimize-autoloader` \<\<\< I think this is the way to go since no-dev will NOT install the development libraries\.... this is what I did on AWS initially\>\>\>\>\>\>\> `composer update` install all the dependencies\....
  - `sudo chmod -R a+w storage` did this to solve permission errors when trying to run php artisan:migrate
  - mysql: added user and grant permissions (see mysql page on this wiki)
  - log into mysql with the newly created user
  - create database. \<your database name\> in mysql (empty\... since migrate will define tables/columns)
  - `php artisan migrate` setup database
  - `php artisan storage:link` this creates a link from public to storage\... so you can put stuff in storage and have it available (ie: charts)
  - apache\... setup sites available\.... clone existing entry\... and change to point to new laravel folder: Should look like below\.... NOTE\.... the public folder is CRITICAL without it.. you get 403 errors:

<!-- -->

    <VirtualHost *:80>
            DocumentRoot /var/www/html/stockTechnicalAnalysis/public
            ServerName mystuff.paulwinter.co
            #####ServerName stocks.paulwinter.co

            <Directory "/var/www/html/stockTechnicalAnalysis/public">
                AllowOverride all
            </Directory>

    </VirtualHost>

- - apache\... setup sites enabled\....
  - `php artisan key:generate` generates key and saves it to .env file
  - `php artisan down`
  - `php artisan up`
- Sources for coming up with Deployment Steps\...
  - [AWS Doc on deploying Laravel](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/php-laravel-tutorial.html)
  - [Deploying Laravel to Live Server](https://laraveldaily.com/how-to-deploy-laravel-projects-to-live-server-the-ultimate-guide/) Very thorough.. relies on git, covers migrations, updates after initial deployment.
  - [Git](https://techrrival.com/deploy-laravel-production-server-ubuntu-github/) assumes composer is installed\... but this looks great
  - [FTP](https://laraveldaily.com/laravel-and-shared-hosting-working-with-ftp-and-phpmyadmin/) Explains how to deploy Laravel to prod without access to command line\...
  - [Deploy with FTP](https://stackoverflow.com/questions/38510520/how-laravel-deploy-with-ftp) Not great\... but I think this is headed in the right direction\.... see notes about public is the only thing that needs to be copied to the web server
  - [FTP](https://laracasts.com/discuss/channels/laravel/laravel-deploying-to-server-using-ftp) another

### Ongoing Deployments

- `php artisan down`
- `sudo git pull origin master`
  - if you get an error about changes made locally\.... stash\... merge\... see this [Site](https://appuals.com/how-to-fix-git-error-your-local-changes-to-the-following-files-will-be-overwritten-by-merge/)
- `composer --no-dev install` (if new packages have been added\... removed)
- `php artisan migrate`
- `php artisan up`

### Artisan

- Execute this within your project folder will show you laravel version number and also give a list of ALL the artisan commands

<!-- -->

    php artisan

- To get help on a specific function: (eg: this is getting help on make:migration)\....

<!-- -->

    php artisan -h make:migration

- USE THIS! Create multiple files\.... mc creates Model, Migration and Controller\... in addition to the Model\... there's also an -all option that also adds Factory\... it is smart enough to handle the plural/singular\... meaning when you say \"User\" the model and controller will be singular but the database migration/table will be plural

<!-- -->

    php artisan make:model -mc User

    php artisan make:model -c User

this creates the Model & Controller

- To create a migration file (replace users with the name of the table you're creating\... remember tables are ALWAYS in the plural

<!-- -->

    artisan make:migration create_users_table

- Rolls back all the migration and then reapplies them

<!-- -->

    php artisan migrate:refresh

- [Good Article on Frequent php artisan commands](https://www.tutsmake.com/how-to-create-controller-model-in-laravel-8-using-cmd/)

### IMPORTANT!

- Everything hinges on having the MODEL created
- Model assumes a plural table exists\.... ex: create model of CAT\.... assumes it will be getting/saving data to CATS table (notice the \"S\"!!!!)

### Naming Standards!

- Class: Singular: User
- Table: Plural: Users
- Controller: Plural: Users
- [Restful API Searches](https://softwareengineering.stackexchange.com/questions/233164/how-do-searches-fit-into-a-restful-interface) How to handle search
- [Nested Resources](https://stackoverflow.com/questions/20951419/what-are-best-practices-for-rest-nested-resources) Gives examples of how to handle a Company, that has departments, and the departments have employees\....
- [API and Hierarchy](https://www.moesif.com/blog/technical/api-design/REST-API-Design-Best-Practices-for-Sub-and-Nested-Resources/)

### Config

- Configs should be environment agnostic; environment specific items should live in .env files
  - The generic config can pull in the environment file eg: env('API_KEY')

### Database

- update .env (project level) and config\\database.php to provide: host, database, user, pwd
- Important: stop the php server (ctrl c in the window where you started it, above). I was getting a \"connection refused\" error and this solved it. I even ran the php artisan config:clear a dozen times and it didn't fix it
- test via tinker (if you're having problems)
  - php artisan tinker
  - DB::connection()-\>getPdo();
- ran into 1071 error where the migration wouldn't run because email field was too long\... [Solution](https://stackoverflow.com/questions/42244541/laravel-migration-error-syntax-error-or-access-violation-1071-specified-key-wa) changed config\\database.php engine to be: InnoDB

### Tinker

- `composer dump-autoload` if you get \"Class 'UserStock' not found in Psy Shell code on line 1\"\.... run this to reload\....
- used to test your code\... can execute controllers/models\... from command line\....
- `php artisan tinker`
- `$controller = app()->make('App\Http\Controllers\StockDetailController');` create controller variable for the controller that you want to call
- `app()->call([$controller, 'get_stock_counts_by_date_for_filter'], []);`. Call a method/function that exists in that controller
- This allows you to call a function within the model\.... meaning.. you don't have to create the controller\.... to call this\...\...
- `php artisan tinker`
- `$sd = new StockDetail()`
- `$sd->getMaxDate()`

### Migrations

- Table names should be PLURAL
- [Mysql Export to Laravel Migrations](https://laravel-news.com/export-from-mysql-workbench-to-a-laravel-migration) This looks cool.. design in MySQL Workbench\... then export into Laravel.
- these allow you to make database schema changes, rollback changes; also allows the changes to be checked into version control so they can be applied as part of your project deployment
- setting up the database (this creates table in your database that will track which migrations have run:
      php artisan migrate:install
- to create a shell/template where you can update schemas (create_XYZ should be changed to a meaningful migration name):
      php artisan make:migration create_XYZ

  - this will generate a file with the timestamp embedded in it (and the name\... eg: create_XYZ) which will be stored in the database folder of your project
- to run migrations (this will apply all migrations):
      php artisan migrate
- to rollback the previous migration:
      php artisan migrate:rollback
- ERROR: The server requested authentication method unknown to the client'
  - do this\... ALTER USER 'stock_account'@'localhost' IDENTIFIED WITH mysql_native_password BY 'theActualPassword';
- ERROR: Incompatible on FK creation.. Problem.. Autogenerate/increments use unsigned 10\... but integer uses 11\... change the definition on the child table to unsignedInteger
  - \$table-\>increments('id');
  - \$table-\>integer('user_id');
  - USE THIS: \$table-\>unsignedInteger('user_id');

### EMail

- [[EMail "EMAIL ON THIS WIKI"|EMAIL ON THIS WIKI]] see this!
- Laravel 8 recommends: Mailgun or Postmark\.... but supports almost anything\... SMTP\... Amazon Simple Email Service (SES)..
  - Mailgun\... 5,000 free emails per month for 3 months\... then pay as you send\... 80 cents per 1k
  - Amazon SES..
  - SMTP
  - Postmark.. \$10/mo up to 10k emails

### Models

- Create these which is the object that represents the schema
- Command:
      php artisan make:model User
- \$sd-\>wheredate('stock_details.macd_cross_signal_buy', '\>', 'stock_details.macd_cross_signal_sell')-\>toSql();
  - in above\... -\>toSql() will output the SQL that is generated by Laravel\.... helpful to do in tinker to debug\....
- [whereRaw](https://www.tutsmake.com/laravel-eloquent-whereraw-query-example/) Sometimes\... when you can't get eloquent to do what you want.. this is a good alternative.. Eg: comparing two date columns from the database seems impossible (????) but easy to do in raw sql
- // SOLUTION! - -\>whereColumn('macd_cross_signal_buy', '\>', 'macd_cross_signal_sell') = Use this to compare two date fields!

### Database Factory

- These will be used to create data; they rely on the Model (that you just created)
- To create User factory (which will put data into the Users (notice S) table:
      php artisan make:factory UserFactory
- Once created\... go through and add faker for each field\... It will end up looking like:

<!-- -->

    $factory->define(User::class, function (Faker $faker) {
        return [
            'id' => Str::uuid()->toString(),
            'first_name' => $faker->firstName,
            'last_name' => $faker->lastName,
            'email' => $faker->unique()->safeEmail,
            #'email_verified_at' => now(),
            'email_verified_ts' => now(),
            'password' => '$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', // password
            'remember_token' => Str::random(10),
        ];
    });

### Database Seeding

- RUNNING StocksTableSeeder YAHOO\... `php artisan db:seed --class=StocksTableSeederYahoo`
- RUNNING StocksTableSeeder ValueLine VALUE LINE\... `php artisan db:seed --class=StocksTableSeederValueLine`
- ERROR: \"Class does not exist\" (when it really does)\..... need to run this command which regenerates classes\.... Ran into this when I renamed a bunch of files:
      composer dump-autoload
- ERROR: getting RefIntegrity error because ID was junk (eg: 1 when its really a long UUID)\... need to add this to Class:

<!-- -->

        //PLW - Needed because ID is UUID and not autoincrement
        public $incrementing = false;

- The seeder will actually call the factory (created above)
- to create seeder (in this case for Users table)\...
      php artisan make:seeder UserTableSeeder
- After generating\... you'll tweak it to look like this\....

<!-- -->

    class UsersTableSeeder extends Seeder
    {
        /**
         * Run the database seeds.
         *
         * @return void
         */
        public function run()
        {
            $user = factory(App\User::class)->create();
        }
    }
     

- NOTE: you also have to update DatabaseSeeder.php to include your new seeder.. eg:

<!-- -->

        public function run()
        {
            $this->call(UsersTableSeeder::class);
        }

- Once the seeder has been created\... run the db:seed command to actually run the seeder.. the 1st runs all, the 2nd runs just the User seeder

<!-- -->

     php artisan db:seed
     php artisan db:seed --class=UserTableSeeder

- To see UUID\...
  - use Illuminate\\Support\\Str; \<\<\<\< this gets added to top of seeder file
  - 'id' =\> Str::uuid()-\>toString(), \<\<\<\< this gets added within the run function (in the seeder file)

### Routes

- Naming: name plural of resource then . then action\... eg: if the resource is photo\.... then the route could be photos.show
- Route group.. allows you to group similar routes together so they can share configurations

### Authentication

- [Authentication](https://medium.com/fabcoding/laravel-redirect-users-according-to-roles-and-protect-routes-bde324fe1823) Good example of routing to different pages based on User Role
- [USED THIS](https://stackoverflow.com/questions/38530758/laravel-5-2-display-a-session-flash-message-after-user-login-logout-and-registr) This shows how to override methods in the logincontroller to display flash messages\...

### Articles

- [Building Restful API Tutorial](https://www.toptal.com/laravel/restful-laravel-api-tutorial) Great step by step instructions\... but seems like the API was built using regular controller and then the route api.php (not sure if that's right or wrong)
- [API](https://blog.pusher.com/build-rest-api-laravel-api-resources/) another good article, uses resources, collections, jwt authentication\... THIS GUY ALSO WROTE THE REACT LARAVEL ARTICLE THAT I REALLY LIKE
- Resource vs Controller
  - Resource is used for restful API.. and the names are defined (eg: index, show)
  - Controller is more generic and you can create whatever names you like
- Routes\... All Laravel routes are defined in your route files, which are located in the routes directory. These files are automatically loaded by the framework.
  - The routes/web.php file defines routes that are for your web interface. These routes are assigned the web middleware group, which provides features like session state and CSRF protection.
  - The routes in routes/api.php are stateless and are assigned the api middleware group.
- API is case sensitive! stockForUser is not the same as stockForuser . (note u vs U in User)
- When doing requests via Postman\... The request MUST be in the x-www-form-encoded section\... items submitted in the body section get stuffed in the header\.... parameters get stuff in the URL string\....
- [Laravel API with Passport Authentication](https://medium.com/modulr/create-api-authentication-with-passport-of-laravel-5-6-1dc2d400a7f)
- [[ReactJS#ReactJS_with_Laravel]] Articles in ReactJS page of this wiki
- [Laravel & React](https://code.tutsplus.com/tutorials/build-a-react-app-with-laravel-restful-backend-part-1-laravel-5-api--cms-29442) GREAT OVERVIEW OF LARAVEL COMPONENTS AND HOW THEY INTERACT!
- [Part 2 of above Article](https://code.tutsplus.com/tutorials/build-a-react-app-with-laravel-backend-part-2-react--cms-29443)

### Artisan

- I think this lists all the routes/endpoints for your application!: php artisan route:list
- Laravel version: php artisan \--version
- Rollback all migrations, then run them all: php artisan migrate:refresh \--seed
- Same as above but drops all the tables: php artisan migrate:fresh \--seed

### API Routes

- The following MIGHT not be the right way to do this\... but it works\....
- Adding this to the Route/Api.php file will allow you to return all users via this URL: <http://127.0.0.1:8000/api/userPLW>

<!-- -->

     Route::get('userPLW', function() {
       return \App\User::all();
     });

- And this allows you to grab a single user\... using the URL: <http://127.0.0.1:8000/api/userPLW/e30ccda7-3320-46db-8a19-69a1dd5110ab>

<!-- -->

    Route::get('userPLW/{id}', function($id) {
        return \App\User::find($id);
    });

### Views

- See [[ReactJS]]
- 2 Laravel options\... 1) plain PHP 2) Blade template
- [app.blade.php](https://readouble.com/laravel/8.x/en/blade.html) This is a great article describing how to create master template and then inherit it in sub templates 2021-01-05
- [Master Template](https://vegibit.com/laravel-blade-master-template-configuration/) Another great article explaining how to create Header, Footer, Master, Navigation, Includes, Yields, etc
- [Good Description of How to Use Header, Footer, Nav](https://scotch.io/tutorials/simple-laravel-layouts-using-blade) includes, yields, etc
- [Laravel Flash Messages](https://www.positronx.io/custom-laravel-flesh-message-examples-tutorial/) 1 Shot Message Displayed on the Page\.... Think this may be a good way around \"You have Logged In\" showing on the HOME page every time you navigate to that page\....
- [Laravel Flash Message Bootstrap](https://www.pakainfo.com/laravel-bootstrap-alert/)

### Controller

- Organize logic of 1 or more views\... but they don't hold ALL the logic\... think of them as traffic cops.
- Basic controller: php artisan make:controller UsersController
  - creates: app/Http/Controllers/UsersController.php
  - must add at top: use App\\User;
  - must add function (eg: public function index() {return 'Hello World';}
  - to use controller\... add to the route file (routes/web.php): Route::get('/temp','UsersController@index');
  - then access it: [<http://127.0.0.1:8000/temp>](http://127.0.0.1:8000/temp)
- Resource controller\.... which defines all the standard actions (index,create,store,show, etc): php artisan make:controller UsersController \--resource
  - Note.. if doing the above after you already created the UsersController (you have to delete it first)
  - add this in the index function: return 'Hello World!!!';
  - add this to the route file: Route::resource('whatever', 'UsersController');
  - then access it (this will execute the index): [<http://127.0.0.1:8000/whatever>](http://127.0.0.1:8000/whatever)
  - VERY COOL THAT YOU DON'T HAVE TO MAP EACH ACTION
  - add this to the create function: return 'Goodbye World!!!!';
  - then access it (this will execute the index): [<http://127.0.0.1:8000/whatever/create>](http://127.0.0.1:8000/whatever/create)
- API Resource Controller\... similar to resource (no create or edit function):

<!-- -->

    php artisan make:controller API/UsersController --api

- - Add this to the top: use App\\User;
  - Add this to the index function: return User::all();
  - Add this to the REGULAR route file: Route::apiResource('apitest', 'API/UsersController');
  - access it [<http://127.0.0.1:8000/apitest>](http://127.0.0.1:8000/apitest)
  - Add this to the API route file (api.php): Route::apiResource('OfficialAPI', 'API\\UsersController');
  - Access it: [<http://127.0.0.1:8000/api/OfficialAPI>](http://127.0.0.1:8000/api/OfficialAPI)

### Eloquent ORM

- [Mass Assignment!!!!](https://dev.to/zubairmohsin33/understanding-mass-assignment-in-laravel-eloquent-orm-331g) eliminates the need to map every field from the request/form to the object within the controller\... GREAT!
- query scope is a really cool way of dynamically building where clause. you create a function and that returns the where clause\... see stockDetail model
- object relational mapping\.... maps schema to objects
- Getting Data out of the model
  - `$userFilter = UserFilter::where('user_id','>',0)->get();`
  - ERROR\... Ran into a case where I forgot -\>get() on the end of the statement and couldn't figure it out\.... No data returned\... but it didn't throw a hard error
- creating the model\.... create php file in the app folder
  - within file

<!-- -->

    <?php class Painting extends Eloquent {} 

- Laravel is smart enough that if your table is called \"paintings\" it know Painting is associated with it! (even though one is plural and the other is singular)
- to do an insert\.... in the route code\.... there is NO SQL Needed!

<!-- -->

    $painting = new Painting;
    $painting->title = "Mona Lisa";
    $painting->year = 2019;
    $painting->save();

- getting data from database\... gets record from paintings table with an id = 1, and returns (displays) the painting title on the screen

<!-- -->

     $painting = Painting:find(1);
    return $painting->title;

### Advanced

- create session table (not sure if we want to do this). This creates a migration that will be applied at the next migrate:
      php artisan session:table
- create relationships in the model file. For example, a user may have many tasks, that relationship is entered in the user model, and in the task model you would enter a task belongs to a user
  - Exact syntax: ?????

### Execute External Program

- Use Symphony Process to run Python Script
- [Running Python in Laravel Script StackOverflow](https://stackoverflow.com/questions/41020068/running-python-script-in-laravel)
- [Symphony](https://symfony.com/doc/current/components/process.html)

### Storage

- This is pretty cool\... Laravel has filesystem and disks that it can access\... most files sit in public folder\... but it's also possible to set config/filesystem.php to put and get files from S3 [Documentation](https://laravel.com/docs/8.x/filesystem#introduction)

### Tutorials

- Excellent article in spinning up an API returning data in 5 minutes\.... Excellent! [Restful Laravel API](https://www.toptal.com/laravel/restful-laravel-api-tutorial)
- The Lynda.com tutorial (on MyBookLive (shared docs/my eBooks) is good
- [Your First Laravel](https://laravel-news.com/your-first-laravel-application)

### Currency Format

- really php\... but included it in this section since Laravel is what I use for php
- determine which version of php is running `php -v`
- [PHP formatcurrency](https://www.php.net/manual/en/numberformatter.formatcurrency.php) this looks like the way to go\... BUT\.... not sure what has to be installed\.... some say: `sudo apt-get install php7.4-intl` (assuming php 7.4 is what is on the system)

### Errors/Troubleshooting

- 2021-07-25: The out of memory error is happening more and more\... Now getting it even going into a single stock. Did Tinker (see section above) and ran getStockDetailsForTicker and hit out of memory within Tinker\... Tracked it further and found that even \$sd-\>getMaxDate() was hitting the memory error.. Finally figured out that this code `$maxDt = StockDetail::all()->max('asof_dt');` was causing the problem\... It was OK early on but as that table grew it caused problems\.... the :all() basically retrieves EVERY row from the table and THEN determines which is the max asof_dt\.... Changed it to this `$maxDt = StockDetail::max('asof_dt');` and it solved the problem\... AND the site is MUCH MORE responsive
- 2021-04-12: Getting error on AWS whenever I try and access a list page after login\.... \"Allowed memory size of 134217728 bytes exhausted\"\.... increased max memory in /etc/php.ini from 128MB to 256MB\.... Not a great answer\.... but got around the problem\... Laravel through the error after the site had timed out and I had to relogin\... but then I noticed it happened EVERYTIME I logged into the stocks.paulwinter.co site\... and navigated to my_filters\.... in the error log it was always triggered by a handful of core laravel modules\.... model.php (as an example)
- Hostname error or server not found when running migrations\..... had to update servername in the .env file (added .local to the end of the mac name)
- 1071 Specified key was too long; max key length is 767 bytes\")
  - had to set max string length: \]<https://laravel-news.com/laravel-5-4-key-too-long-error> link\]
- Getting UUID was parsing the ID into 17 parts\..... found out it was caused by the incrementing\.... needed to add: public \$incrementing = false; to the model containing the UUID
- `protected $primaryKey = 'ticker';` need to add this in your model class if you are not using id as the PK\.... solved the issue\... Unknown column 'id' in 'where clause'
