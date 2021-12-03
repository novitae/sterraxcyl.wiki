# 👉 Examples of usage
## Example on a big account (Mark Zuckerberg aka [@zuck](https://www.instagram.com/zuck/) on instagram):
### At first, let's scrape he's following list:
![](https://i.imgur.com/K6ngJVL.png)
1 - The submodule i am choosing (here export, to export his list of following),  
2 - The username of my target (here zuck),  
3 - The list i want to scrape (here following),  
4 - My instagram SessionID.  
### _If the following error message happens, do the following:_
![](https://i.imgur.com/ppVRNOV.png)
#### Type `2`, to export as a part the data that have already been extracted. You should get the following message:
![](https://i.imgur.com/l5b1fER.png)
#### Copy the path, and re-enter the command from before, but add the argument `--part "PATH GIVEN"` as following:
![](https://i.imgur.com/XvBZZoe.png)
#### If the errror happens again, just retype the exact same command as before, the data exported this time will be appened to the json part file.
### At the end you should get:
![](https://i.imgur.com/o4J5qH6.png)
#### Copy the path given to you (in my case: `/usr/local/lib/python3.9/site-packages/sterra/export/zuck_following.Dec-02-2021;19-48-09.xlsx`).  
#### We're going to use it to determine the potential close social circle of Mark Zuckerberg.
![](https://i.imgur.com/96f2AmJ.png)
1 - The path,  
2 - To print url instead of usernames,  
3 - To get the list from the less to the much probable to be in personnal circle.  
![](https://i.imgur.com/iibNMRO.png)
#### Here are the 3 highest probabilities accounts:
| lilyisaboss | jaiona | jolivan |
|:-:|:-:|:-:|
| ![](https://i.imgur.com/1sKyIAu.jpg) | ![](https://i.imgur.com/mH86Naq.jpg) | ![](https://i.imgur.com/u3H3HVS.jpg) |  

They all seems very personnal.
## On little accounts:
- Analyzing the mutuals list will be more efficient,
- You can also check in the followers / following list "college", "city", "university", basic terms like this that can give an idea of the location of your target.