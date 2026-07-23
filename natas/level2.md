# Natas Level 2
## Initial observations
![Level2](images/observation2.png)

## Successful Approach
I continued to look through the content's page to see if there was anything suspicious or hidden, and I realised it mentions an image being embedded but the page didnt show any image. I took a deeper look into this and followed reccomendations to look for directory names available on the source page of this level and I thought maybe I should try accessing the path "files" because “files/pixel.png” suggested there is a directory “files” where the image was stored “pixel.png” is stored.
![Image1](images/level2Image1.png)

I attempted to access this “files” path via manipulating the url and i was able to get into the file without any errors that restricted my access to this page. besides the image file, there was a text file called users.txt and I was able to find the password for level 3 alongside other usersnames and passwords.
![Image2](images/level2Image2.png)

## Unsuccessful Approach Documentation
This level was took significantly longer compared to levels 0 and 1 because of the message for this level being “There is nothing on this page”. This message caught me off-guard because all I knew was to use the inspect element to view the HTML document for comments like levels 0 and 1, however I was stuck for 20 or so minutes just digging through different aspects of the inspect element such as cookies, network layer such as query messages and images if there was any embedded content within them. I was then stuck because I didn’t know what else I could do if it was true that the password wasn’t on the home page and where else it could be. I searched up web security vulnerabilities that are common so that I can get a grasp of what direction I should look towards but most of the methods seemed too complicated and I was only at level 2 of Natas when there is another 28 levels.

## Security concept and reflection
This level’s vulnerabiliy is that it did not properly deny my access when I attempted to visit the “files” directory and that the design of this web page is flawed in exposing private information such as the existence of this “files” folder when it uploaded the image file. This explores the concepts of encapsulation and authenticated access because the image could be placed in a folder of images used to upload to the web page and private information should not be uploaded along with the images. In regards to authenticated access, I should’ve been denied access for directory indexing, but instead I was able to easily access a folder containing private information which is a break in security.