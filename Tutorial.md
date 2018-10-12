# Design Tutorial

## Intro
Laravel in my opinion is a fantastic PHP framework for the backend of your software. I love Laravel and will always love it. Laravel follows the MVC (Model, view, controller) design pattern, however, I don't really enjoy the Blade template engine. It's a great engine but I prefer single-paged web applications. They feel more like actual software than a traditional web page (Must reload the browser for another resource or view). 

I chose ReactJS as it's a fantastic framework for creating a template of HTML that adds state and properties to your components and allows you to remove code duplication in your application. I don't like code duplication and anything I find that is duplicated I remove it.

Of course implementing ReactJS to Laravel is trivial but can be tedious when you want a full working application without having to always set things up from the getgo. This template starts you out at square one with everything you need on the backend and the frontend. You just need Node Package Manager, Composer, and PHP installed on your development environment. 

I recommend using XAMMP as a development server for this template. You'll notice that in your webpack.min.js file at the top you have two variables that are defined.

```js
let AppName = 'PhatChat';
let AppRoot = 'htdocs';
```

These are used in a post-script after you build your frontend using `npm run dev` or `npm run watch`. `htdocs` is the naming scheme that XAMPP uses. Though if you use any other server you need not worry because you want to build your `app.js` file in the `public` directory when you deploy your application. (More on that later for the noobs). The post-script only runs when you run `npm run dev` this will copy everything in your `public` directory to `htdocs`. You can adjust this script to your liking though if you're more advanced. (webpack.min.js is in the root directory of this template, ~line 51 is where the copy happens).

## The backend 

I'm not going to go into full details with this but I setup Auth to match what is on the frontend. You can change how these forms look but the backend shouldn't need too much tweaking. Everything else though would be the same as you would expect for Laravel. Follow the design patterns Laravel uses and everything will workout great.

## The frontend

This is where everything is, once you setup your backend you want to create a perfect frontend for your users. The frontend as mentioned above uses ReactJS and the Flux design pattern. You can remove everything and rebuild it for Redux but I like Flux as it is similar to MVC. Your Models are your Stores, your Views are your Components, and your Controllers are your Actions. Sorta. The location of the front end is `resources/assets/js/`

There are a couple classes I put in that I'll go over first.

1. The Router
2. The AppDispatcher
3. The RenderManager
4. Constants

### The Router

I setup the Router as a "Store" for your Routes. These routes are defined in the `routes.js` file. The names of your routes should follow the names of your Actions. I.e. why I said your Controllers are your like your Actions. For instance `LOG_OUT` is an action but it is also a route `/logout`. So your URL should match your Action since an Action is something the application needs to do, a Uniform Resource Locator is a way to do something, or find something.

First register your constants. For instance `const GET_ADDRESS = 'get-address'` You can use this to Identify your Action and Route. Register your route in `routes.js` at the root of the frontend. Next go into the directory `actions` and you'll find a file called `ActionRepo.js`. Include your actions here. If you don't the action won't be registered.

There are examples for Routes, Actions, Stores, and even Components for you to look at.

### The AppDispatcher
There really should only be one dispatcher for a single app. However if your app gets larger (Please wait as I want to be able to scale this Template to have multiple modules).

When you `dispatch` an action to the dispatcher you want to have the following 
```js

```