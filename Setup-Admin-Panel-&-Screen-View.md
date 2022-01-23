# 1. Installation
The installation guide is written to help you build and deploy the project on a server.

> To install the Admin Panel correctly, you should first follow the installation steps of the [Server Configuration](https://github.com/NHL-S-Vigmo/docs/wiki/Server-Configuration) and the installation steps on how to [Run the api](https://github.com/NHL-S-Vigmo/docs/wiki/Run-the-api)

After running the server and the api, start by downloading the project and saving it to your new favourite folder. Once you have installed the project open a terminal at the root path of the Admin Panel project. You can quickly do this by typing `cmd` in the navigation bar and pressing `enter`.

![open-cmd-help](https://raw.githubusercontent.com/NHL-S-Vigmo/Admin-Panel/main/docs/img/open-cmd-help.png "Open CMD")

With the open cmd tab (where the path should end with the name of your favourite root folder where you installed the project) type the following command: `npm install` and pressing `enter`. This may take a minute or two. Do not close the window, you will need it after the configuration part.

## 1.1 Configuration
To setup the project, we need to set some configuration values in order to work correctly. These values have to be stored in an `.env` file.
- Create your own `.env` file in the root folder
- Set the values from the example below according to your environment.
  ```
  REACT_APP_DATA_URL=http://localhost:6965
  REACT_APP_AUTH_URL=${REACT_APP_DATA_URL}/authenticate
  REACT_APP_SCREEN_AUTH_URL=${REACT_APP_DATA_URL}/authenticate_screen
  ```
- Save the file

The `REACT_APP_DATA_URL` is the url where the api is served. The `REACT_APP_AUTH_URL` is the route where the application wants to authenticate the user. For most instances you dont have to change the authentication url.

## 1.2 Building the project
In the console window that we left open before the configuration part, we can build the project. Build the project by running the `npm run build` command. A folder will be created inside your favourite folder where you saved the project named `build`. In the folder are all the compiled assets that we need to run the project. 

## 1.3 Run the project
After building the project, put the file contents of the build folder in any webserver that can read static files. When you navigate to the url in your browser, it should show the welcome screen like the screenshot below.

![welcome-screen](https://raw.githubusercontent.com/NHL-S-Vigmo/Admin-Panel/main/docs/img/welcome-screen.png "Welcome Screen")

When you click on the `Go to admin panel` button, you will be redirected to the login screen [http://localhost:3000/#!/login](http://localhost:3000/#!/login)

![login-screen](https://raw.githubusercontent.com/NHL-S-Vigmo/Admin-Panel/main/docs/img/login-screen.png "Login Screen")

The default username and password are `admin` and `changeme`. After logging in, it's adviced that you first of all change the username and password. You can now use the project to show information on a screen. To view the information, the slides should be linked to a slideshow which should be linked to a screen. The screen provides you with an unique auth key. For instance `AdyXwfnFSBY2oN4TjubQmCE6PRnFt535`. The key can be added to the base url with a `/#!` in the middle like so: http://localhost:3000/#!/AdyXwfnFSBY2oN4TjubQmCE6PRnFt535. It's now possible to view the slideshow.