
# REST API

A REST API is an interface that conforms to REST conventions. In this project, we did not create this type of interface. However, we did utilize Firebase's REST API for Realtime Databases. 

Using the `urequests` package in Micropython, there are two main functions we can utilize:
1. `urequests.post(URL, DATA, HEADERS)`
    - this function performs as POST operation to the Realtime Database URL
    - the data, which in our use case is a json formatted dictionary, is placed in a new object that is labelled via the URL. For example, if the URL is **https://<our-base>.firebasio.com/object1.json**, we will create a new json object called **object1**
    - HEADERS provide context for our request, and we use the HEADER = {"Content-Type": "application/json"} to inform the server that our data is JSON data
2. `urequests.get(URL)`
    - we do not use this in our code, but it could be used to query our data from Firebase if needed