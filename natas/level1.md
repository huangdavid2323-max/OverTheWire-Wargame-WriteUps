# Natas Level 1
## Initial observations
![Level1](images/observation1.png)

## Unsuccessful Approach Documentation
None.

## Successful Approach
The page began with the same plaintext as level 0, however there was a second message saying “but rightclicking has been blocked!”. I was able to inspect the HTML document of level 0 by rightclicking and the web page would deny my ability to right click after I attempted to do so. I then googled alternative methods to view the web page’s HTML document and on macbook’s it is “option + command + i”. I attempted this method and it worked to my surprise, I navigated to the same place I found level 1’s password from level 0 and also successfully found the password for level 2.

## Security concept and reflection
The vulnerability in this web page is that the web developer stopped an adversary such as myself here from accessing the HTML document with right clicking, however they do not remove the alternative angle of simple using keyboard shortcuts to  access the HTML document as well. This shows that to securely defend a system from being breached, it is important to adopt an attacker mindset and think of variations of attacks rather than removing only one method of the attack.