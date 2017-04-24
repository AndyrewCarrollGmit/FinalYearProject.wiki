<h2> Main Functions</h2>
<p> My application focuses on using the <b> sms-plugin </b> and the <b> translatr.org </b> API  incorporated together to send an SMS message in a translated language selected by the user. The user opens the application to which then they are greeted with a Splash-screen followed by the main page. Here they will be able to begin using the app, firstly they enter the number, then the language and then the message. 

A small feature I added is that the message cannot be sent unless a 10 digit number and a message have been included. The user must be connected to the internet in order to call the API and get the translated text  and also have  free-texts or credit in their phone or else the SMS will not send. The main features of the application are done in the <b> app.js </b> file. The include the HTTP get request for the API, the code to send the SMS and also the SQLite database which I have created a table, but unfortunately I couldn't get it to fully work, it create the database and table but would not enter any values so therefore the table would be empty. </p>

<h2> What is an API? </h2>
<p>An Application Programming Interface, is a way of two software programs being able to communicate with each other. For E.G In my application I send a get request to the url http://www.transltr.org/api/translate it is  done in json and looks for parameters such as text, to, and from. So  in my application I have each parameter set such as <b> sms.number </b> & <b> sms.message </b> and the default language set to English. The sms.number and sms.message are used as ng-model components which bind the values of html controls to application data. </p>

<h2>SMS Plugin</h2>
<p> </p>