# video-conferencing-webapp-flask

This is a simple web-based video conferencing application using Flask and Twilio Programmable Video.

## Installation Instructions

To install the application on the system these steps needs to be followed:

1. [Create a Free Twilio account](https://www.twilio.com/referral/7fB3Je)
2. [Generate an API Key](https://www.twilio.com/console/project/api-keys) 
4. Then we can upload our code into github
5. We create a *.env* file by copying values of Twilio account's SID, API Key SID and API Key Secret from our twilio dashboard.
6. We execute `python app.py` in terminal to start the server.
7. Then we navigate to *http://localhost:5000* on our web browser. Connecting to the service from a phone or another computer may not work, as browsers require a secure (HTTPS) connection to give access to the media APIs. In that case, We use [ngrok](https://ngrok.com/) to give our application a temporary HTTPS URL.


