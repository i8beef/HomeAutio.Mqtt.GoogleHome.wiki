This application needs to be registered with Google as an Action.

Prior to doing this, you *must* have done the following:

1. Get the application running.
2. Setup a Dynamic DNS address for your public IP. You will need this DNS address for the SSL certificate checks.
3. Forward port 443 through your router to the server at the port that the application is exposed on.
4. Proxy the application through nginx to provide SSL protection, and expose it on port 443 (or map that later in the router, your choice). I recommend looking at [Lets Encrypt](https://letsencrypt.org/) for the SSL certificate setup.

# Register 

To register your app, go to [Google Actions Console](https://console.actions.google.com/).

1. Create a new project in Actions Console. You can name it anything you want.
2. Skip adding options if presented.
3. On the dashboard for your action, click on "Actions" under the "Build" header in the left hand menu.
4. Add an action, and scroll down until you find "Home Automation" template. Add this Action.
5. You'll be asked for a URL for your action. This should be the *publicly* accessible URL that you expose for the "smarthome" route. I.e., if proxying this application through nginx at `https://mydomain.com/google/home`, it would be `https://mydomain.com/google/home/smarthome`.
6. Back on the dashboard, click on "Invocation" in the menu, and enter a name for your action. This isn't really used, its just a requirement for Google. It has some requirements for this that are documented on that page.
7. Click on "Directory Information" under the "Deploy" menu item, and fill in everything required here. Again, none of this will ever be used because you aren't going to actually publish this Action for others to use, so most of what you put here doesn't matter.

# Account Linking

Account linking sets up the OAuth 2 linking to this application.
