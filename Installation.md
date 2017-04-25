<b> Before starting to create an Ionic Application the following steps have to be done: </b>

<b> First Install Node.js  </b>            
                         
                         https://nodejs.org/en/



<b> Once installed inside the Node.js prompt type: </b>
                  
                        npm install -g cordova ionic
              


<b> After installing Ionic & Cordova type: </b>

                     cd desktop
                     Ionic start myapp blank

<b> This will create a blank template folder on your desktop called "myapp". You can now begin creating your application, I chose the editor <b> Brackets </b> which can be downloaded from  </b>
              
                  http://brackets.io/

<b> After you have started creating your application you can view it by:</b>

                     cd desktop
                     cd myapp
                     ionic serve   

<b> To Add platforms to your application: </b>   

                     cd desktop
                     cd myapp
                     ionic platform add ios
                     ionic platform add android

<b> To build and run the application on Android first the android SDK has to be installed from: </b>

                      https://developer.android.com/studio/index.html


<b> To view and run it on an android phone the following steps should be followed:  </b>   

                     cd desktop
                     cd myapp
                     ionic build android
                     ionic run android

