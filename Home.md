Welcome to the callstatus-notifier wiki!

##Logic
- We allow user to manually start and stop the indicator
- For Skype we
  - Notify user an easy way to star the indicator just by clicking on a baloon
  - Stop the indicator when a call stops (when call is eneded or rejected), provided no other call is in progress, or prompt a message stating the users who are currently active
- When the indicator is started, an LED buld is illuminated, and a buzzer is set to active for very short time, just to attract the people, saying a call is going to be started.

##Design
[[https://github.com/nuwansenaratne/Uploads/blob/master/Call_Notifier_Architecture_Diagram.png]]

##Issues
- From the experience we got, Skype library (Skype4COM.dll) has below identified issues.
  - Don't have a way to identify the time where Skype is updating. So, after subscribing for methods like onCallStarted, they are getting unsubscribed once Skype is restarted, after updating.
  - Sometimes, already subscribed methods are automatically unsubscribed, so that need to put extra effort to enhance the reliability

##Hardware
- Main device we are using is [Particle Photon](https://github.com/99xt/callstatus-notifier/wiki/Particle-Photon)
- Indicator (LED bulb)
- Buzzer
- Transistor circuit to control the indicator via the Particle Porton
  - It might be a risk to connect the indicator directly to the Photon device, so that the actual current for the indicator is controlled via a transistor

##Limitations
- Currently only Skype is considered and we may extend to other communicating software as well. However, triggering manually can be used until a supported version is available.
