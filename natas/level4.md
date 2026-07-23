# Natas Level 4
## Initial observations
![Observation4](images/observation4.png)

## Methodology
I started this level by using the hint as a way of finding which direction I should search in so that I didnt waste time like I’ve done for the previous 3 levels. The message for this levels page is “Access disallowed. You are visiting from "http://natas4.natas.labs.overthewire.org/" while authorized users should come only from "http://natas5.natas.labs.overthewire.org/“”.  When I first saw this message I just refreshed my screen because I thought it might’ve been an error on my end, however after refreshing 3-5 times I realised this message is deliberate and the challenge of this level will be centred around the network layer with HTTP requests.

## Unsuccessful Approach
I began first by visiting natas level 5 because there may be hints there or the login page is different, but it was a regular login page just like every other level and i realised I need to somehow make a HTTP request but change the reference location to come from natas level 5’s login page. I didn’t exactly know how I could make this request using Google builtin tools so I googled the method in how I could acheive this. This method did not work because when making fetch requests using web builtin tools, my browser is stripping my custom Referer header on cross-origin request and I only realised this after making the fetch request because the result indicated the Referer header did not change.

## Successful approach
I then remembered I still had this application I used last year when taking COMP1531 caled "AdvancedRestClient" and I researched how to use that client again for making a HTTP GET request and I was able to successfully get a response payload containing the password to the next level.
![level4Image1](images/level4Image1.png)

## Security concept and reflection
This exercise reflects the need for a robust verification process that involves authenticating a user from server-side rather than client-side because user's can easily manipulate HTTP payloads using third-party clients.