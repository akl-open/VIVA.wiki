# VIVA  
### (**V**oice **I**nvoked **V**irtual **A**ssistant)

The aim of this Innovation challenge is to use virtual assistants to help customers get quick answers to basic questions relating to Auckland Libraries. Currently if a customer wants to know a particular library’s opening time, they need to either call up the library or go on to the library’s website. Currently if someone asks Google or Alexa the sites and times data reported is outside Council control and also returns non-Council library sites. Using VEVA this information can be presented to users in a quick and familiar interface.

The MVP for this solution is to have an assistant that can tell you what your nearest Library is as well as their opening times. Other queries such as library services are also being implemented but are of a lower priority.

The current set up supports Alexa and Google Assistant1. The Jovo framework is used to create multiplatform actions/skills that work across both voice assistances.

The framework is currently hosted on AWS as a lambda expression and uses Google Sheets as it’s data source. The Google Sheet document is hosted in the VEVA google account. This can be changed into a database or an API sometime in the future.