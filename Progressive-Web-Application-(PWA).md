# Summary
A Progressive Web Application (or PWA) is a web application that can be installed on the user's device (phone, tablet, or pc). 

# Create an app manifest
Creating an app manifest is straight forward, it needs to include a name, short name, icons (for 16x16 all the way up to 512x512), a start URL (usually "." will be fine), display, theme_color, background_color, and orientation (in case you have an app that you may want to force the user to turn their phone to landscape e.g., a mobile game.

One of the core purposes of this is to allow the app, when installed to a device, to know which icons to use when and how to open the app when there is no url bar given it will look similar to a native app on launch.

![image](https://user-images.githubusercontent.com/4291769/187774303-c2322352-36e4-48c6-9ffe-683f397c2b50.png)

# Add it to your base HTML template

Once you have the manifest, it should be as easy as adding it to your base html template within the head tags

![Screen Shot 2022-08-31 at 4 20 30 PM](https://user-images.githubusercontent.com/4291769/187774636-9545c328-ff31-449f-a7e6-8226bc934fac.png)

# Create the [service worker](https://developers.google.com/web/fundamentals/primers/service-workers/)
For creating the service worker, we followed a simple tutorial here: https://youtu.be/IaJqMcOMuDM

Effectively this service worker does a few key things: 
1. (outside of the service worker) check if the browser allows service workers by attempting to register the service worker
2. creates a cache to enable offline usage of the app
3. checks if the app is online, if it is, enables normal usage of the app until offline in which case it renders a possible offline html page
4. activates the cache for usage while online and the browser allows it

The contents of the service worker and what it does is below
![image](https://user-images.githubusercontent.com/4291769/187775731-7d00d5dc-6b5d-4f99-821c-95d63c54a38b.png)

# Add a <script> block to your base HTML template to load the service worker

The script for the service worker is in the body of the main html
![image](https://user-images.githubusercontent.com/4291769/187775648-7a7734e3-14d3-47ef-b44e-f27db7c9f1ab.png)


Once you have these steps completed, your app should be able to be used as a PWA. If you are still having issues, try running the lighthouse check for Progressive Web applications in your developer console to see what else is missing

![image](https://user-images.githubusercontent.com/4291769/187776222-6a2a295e-b783-447e-9359-a041c731f7fc.png)
