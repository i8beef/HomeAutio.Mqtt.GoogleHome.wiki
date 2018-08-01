This application needs to be registered with Google as an Action.

# Register 

To register your app, go to [Google Actions Console](https://console.actions.google.com/).

1. Create a new project in Actions Console. You can name it anything you want.
2. Skip adding options if presented.
3. On the dashboard for your action, click on "Actions" under the "Build" header in the left hand menu.
4. Add an action, and scroll down until you find "Home Automation" template. Add this Action.
5. You'll be asked for a URL for your action. This should be the *publicly* accessible URL that you expose for the "smarthome" route. I.e., if proxying this application through nginx at `https://mydomain.com/google/home`, it would be `https://mydomain.com/google/home/smarthome`.

