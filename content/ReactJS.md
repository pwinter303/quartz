---
title: ReactJS
tags: []
category: Computer
subcategory: Programming & Databases
publish: true
---
## Setup/Installation

- Add React to your Laravel Project (I did this)\... execute these within your project\....

<!-- -->

    php artisan preset react
    npm install && npm run dev

- Install React as a StandAlone App (also did this on the MacBookPro\... but think the above is what I'll end up using)

<!-- -->

    npm install -g create-react-app
    create-react-app my-app
    cd my-app
    npm start

- Access the app at: <http://localhost:3000>
- or\..... the NPX command does a temporary install of create-react-app (I assume temporary means its installed in the project folder vs globally (?) this takes care of the 1st two steps above..

<!-- -->

    npx create-react-app my-app

- Articles describing how to do the setup\...
- [React Setup on Mac](https://www.robinwieruch.de/react-js-macos-setup)
- [React Setup on Mac](https://www.techomoro.com/how-to-install-and-set-up-react-on-macos-x/) Uses Homebrew

## Builds

- Must be done after any changes\...

<!-- -->

    npm run dev

## Process: Create A Page

- in IDE: Navigate to: resources/js/components
- Add new js file.. name it the new page name: eg: UserStockCreate
- Add the react code
- Open: resources/js/components/App.js
- Add the new route to the page you created
- Build (see above)

## Errors

- 404 error whenever I tried to have multiple slugs\...
  - first worked but trying a url to access the 2nd got 404

<!-- -->

                            <Route exact path='/' component={StocksList} />
                            <Route path="/user/:1" component={UserStocksList} />

- Had to update web.php

<!-- -->

    Route::view('/{path?}', 'app');
    Route::view('/{path?}/{path2?}', 'app');
    Route::view('/{path?}/{path2?}/{path3?}', 'app');

## Examples

- [ReactJSExamples](https://reactjsexample.com/tag/search/) tons of examples
- [Search Example](https://medium.com/@imranhsayed/live-search-with-react-instant-search-pagination-6acd476af756)

## Books

- [ReactJSBook](https://books.goalkicker.com/ReactJSBook/)

## ReactJS with Laravel

- [React Larvel Application](https://blog.pusher.com/react-laravel-application/) This is my favorite\...
- [Consuming Laravel API in React](https://medium.com/graymatrix/consuming-laravel-api-in-react-b08c36acf5a9) Medium
- [Laravel & React User Auth](https://medium.com/@000kelvin/setting-up-laravel-and-react-js-the-right-way-using-user-authentication-1cfadf3194e)
- [Laravel & React](https://code.tutsplus.com/tutorials/build-a-react-app-with-laravel-restful-backend-part-1-laravel-5-api--cms-29442) GREAT OVERVIEW OF LARAVEL COMPONENTS AND HOW THEY INTERACT!
- [Part 2 of above Article](https://code.tutsplus.com/tutorials/build-a-react-app-with-laravel-backend-part-2-react--cms-29443)

## Running ReactJS on Apache

- [Steps for doing it](https://gist.github.com/ywwwtseng/63c36ccb58a25a09f7096bbb602ac1de)
