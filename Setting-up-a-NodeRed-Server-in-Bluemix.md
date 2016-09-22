#Get access to a NodeRed server (usually through IBM Bluemix)
To show you how to program your own LoRa Application Server we chose NodeRed as a simple development platform. If you have access to a server and know how to install software on it, you can go ahead to [nodered.org](http://nodered.org/) and follow the instructions to set up NodeRed. Sometimes, you might not have access to or knowledge about server installations and that's where IBM Bluemix comes in:
* Go to  http://nodered.org/ and click on the button next to "To try it out on IBM Bluemix": IBM Bluemix will be opened. Log in with your account if you have one. If not, follow the Sign Up instructions.
* After validating your email it will ask for an organisation and country. Choose a name of your LoRa project and country UK and click on create and choose a space name (like "dev") and click on I'm ready. You will see a Bluemix dashboard.
* Go back to http://nodered.org/ and click on deploy to Bluemix again and sign in with your new account.
* Pick an alias and continue
* Now you can choose the name of your Bluemix app. This will also be used for your server-domain name, so choose something like "nodered-<yourname>" if it is available.
* Select the region UK, Organization and space you have chosen above and hit deploy. This creation & deploying process can take a few minutes :).
* After it's finished, click on "view your app". Save the link you see in your browser address, this should be something like "nodered-<yourname>".eu-gb.mybluemix.net. or "nodered-<yourname>"."region".mybluemix.net.
* Click on the flow editor to open the NodeRed instance, you can use NodeRed!

# Password protect NodeRed on Bluemix
Now everyone can open your node-red editor with the link and read and write your flows. Let's password protect it.
* Go back to your initial node red link and click on "Learn how to password-protect your instance": 
  * This includes going to the Bluemix dashboard (https://console.eu-gb.bluemix.net, click on your Node-Red app in the dashboard, go to environment variables, click on user-defined and add two variables as instructed.
  * _Note that if you have problems finding the environment variables of your NodeRed app in Bluemix, you might want to try to use Bluemix in classic mode (click on your settings at the top-right of your Bluemix dashboard to find this option)._
* Your application will be restarted, so you might get an error if you go back to your NodeRed link. After a few moments it's restarted and you see a password screen when opening NodeRed.


You have a working NodeRed instance :)!
