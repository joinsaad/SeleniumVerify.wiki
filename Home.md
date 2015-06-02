SeleniumVerify is a small utility to solve a very common problem. "To verify your locators". This is a common problem when you are creating scripts in Selenium Web Driver. You select a locator with the help of firebug or firepath. But when you use this locator, it turns out it is not working. Or this locator is not finding a unique element. 
Then you again have to change your locator in the script, close your browser, run the whole script again and check again if this time it is working or not. If not, then repeating the whole process again. 
This is a very time taking thing. 

To solve this issue, I have created this utility. After selecting the locator, you can use this utility to "Verify" it before putting that in your code. You just have to open the browser once using this utility. If your locator works in this utility, it will definitely work in your code. Because this utility has used the Web Driver API. If your locator does not work in the utility, you don't have to close the browser, instead try the new locator right in the utility and see if it is working. No re-opening of the browser is required. It will save ample amount of time. 

See the screen shot below. 

![](http://binaryclips.com/wp-content/uploads/2015/06/Final-1024x565.png)

You can also try different scripts right from this utility. 

see the second tab "Test your Script"

![](http://binaryclips.com/wp-content/uploads/2015/06/Final2-1024x565.png)


