Welcome to the Laravel-React-Template wiki!

### For future reference
This app uses ReactJS as a front-end technology and uses the Flux design pattern for managing components, actions, and routes. The backend is the LAMP stack.

### Steps for installing dependencies for development
1. php artisan preset react
2. npm install
3. npm install --save react react-dom
4. npm install --save react-bootstrap
5. npm install flux

Once these are installed (Which they should be) You can start working on your app.

### Final steps
1. composer install (or composer update)
2. create the .env file and update each variable as needed
3. php artisian key:generate
4. php artisian migrate --seed

### Design Choice
Even though Blade is a great template engine, it is difficult to use in single page web applications and can break the UX for users. Instead, this template uses the bare minimum of Blade to serve what is needed to the front end. ReactJS takes care of everything else and even allows multiple modules for ReachJS.

The front end is written in the directory `resources/assets/js/`


