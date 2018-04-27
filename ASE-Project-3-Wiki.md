Professor : YugYung Lee

WIKI Link: https://github.com/KranthiKumarGangineni/ASE-Project1/wiki/ASE-Project-3-Wiki

**Team Member 1:**

`Name: Kranthi Kumar Gangineni`

`Mail Id: kgh68@mail.umkc.edu`

`Class Id : 6`

`Contribution: Worked on Unity Tool for Augment Reality Implementation, Twitter Social networking Interaction`

**Team Member 2:**

`Name : Linga Sai Yuvesh Venketa Kotiala`

`Mail Id: lkbqc@mail.umkc.edu`

`Class Id : 14`

`Contribution: Worked on Unity Tool for Augment Reality Implementation, Twitter Social networking Interaction`


**Team member3:**

` Name: Sree Naga Sayana`

`Class ID : 33`

`Mail ID: ssmbg@mail.umkc.edu`

`Contribution: Worked on Unity Tool for Augment Reality Implementation, Twitter Social networking Interaction`

**Team member4:**

` Name: Hari Manasa Ganganagunta`

`Class ID : 5`

`Mail ID: hgq2v@mail.umkc.edu`

`Contribution: Worked on Unity Tool for Augment Reality Implementation, Twitter Social networking Interaction`

***
Project Increment Phase 3
***

Added the below described features:                                                                           
1.Accomplished with AR implementation part. 3D Display of the ingredients for a recipe named Smoothie are displayed using Unity Tool.                                

2.As a part of interaction through social networking, we have used twitter search API. This was achieved by following the below pattern                                                                                 
     a. Interaction with twitter                                                                                  
     b. Using of Twitter search API to fetch the popular tweets for the hashtag (Recipe name like #smoothie)              
           
**Unity tool for AR implementation:**                                                                                                                                                                                                  
Unity tool is used for the displaying of the 3D objects for the ingredients present in any of the recipe.

**Twitter Search API:**                                                                      
https://developer.twitter.com/en/docs/tweets/search/api-reference/get-search-tweets    

**Implementation:**                                                                                     
We have installed unity and appened 3D images in AR Camera and ImageTarget folder. Appened apple, yogurt, banana images in to a bowl.                                                                       
The bowl images is downloaded from vuforia. Vuforia Developers portal is the site where we stored the database and a target. In the project the target is bowl.                                              

Please find the screen shots below:                                                                                                                 
**Target image**                                                                       
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment3/Documentation/bowl.jpg)

**Licence Manager**                                                                         
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment3/Documentation/licence%20manager.png)

**Target manager**
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment3/Documentation/Target%20manager.png)

**Task manager**
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment3/Documentation/Task%20manager.png)

**Bowl object points**
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment3/Documentation/bowl%20object%20points.png)

**Unity screenshots:**
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment3/Documentation/templete%20import.png)

![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment3/Documentation/unity%20coordinate%202.PNG)


![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment3/Documentation/unity%20output%202.PNG)

![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment3/Documentation/build%20preferences.png)


**Once unity configurations are done, we will be copying AndroidManifest.xml of our Project to Unity and we will be exporting the Project by clicking Export button in below Screenshot**


![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment3/Documentation/Exporting.PNG)


**Once export is done, folder structure will be like below**

![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment3/Documentation/ExportedFolderStructure.PNG)




We have created a button once the recipe details are displayed in the application as shown below:
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment3/Documentation/AR%20button%20screenshot.jpg)

On click on the button, the following output is displayed on the screen.
![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment3/Documentation/AR%20output.jpg)

we have successfully implemented Augmented Reality. 

**Twitter Hashtags**

In this, we will be interacting with Twitter to put up a search based on Dish Name and show 5 HashTags details regarding that search.

**Created a new Application in Twitter**

![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment3/Documentation/TwitterKeys.PNG)


**Generated Access Tokens and Secrets**

![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment3/Documentation/TwitterAccessToken.PNG)


**From Code perspective, we will be adding below required libraries in Project**

`compile 'org.twitter4j:twitter4j-core:4.0.2'`
`compile 'com.twitter.sdk.android:twitter:3.1.1'`
`compile 'com.twitter.sdk.android:twitter-core:3.1.1'`

**To Access Twitter added Code to set our Access and Consumer Token's and Secrets.**

`ConfigurationBuilder configurationBuilder = new ConfigurationBuilder();`
            `configurationBuilder.setDebugEnabled(true).setOAuthConsumerKey("rp0v0X6R57uNLHo8zH2UAhN71").`
                    `setOAuthConsumerSecret("B8FmARiycq0UqR1bV9ZNS1sIbTOmVXctxPNEHt6G79LwRD1myQ")`
                    `.setOAuthAccessToken("968744935993364486-4jdDSWRTey9tN8t0LGH5vlfFNs3tvOD").`
                    `setOAuthAccessTokenSecret("LYOxuwdxcEBEyL3FWtbrbiqIvhdNc0GRunh6UGlrJx1mW");`



**We are using "TwitterFactory" to fetch the tweets by querying with the Recipe name like below,**


`Query query = new Query("#"+ StringUtils.normalizeSpace(recipe.getRecipeName()));`

_Note: StringUtils.normalizeSpace will remove spaces in the Input String if present._


**Then, we will be fetching the tweets and iterating them to set those into 'TextView' in Recipe Screen**

![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment3/Documentation/TweetsIteration.PNG)


**Screen will look like below once we click on the Dish**

![](https://github.com/KranthiKumarGangineni/ASE-Project1/blob/master/Project-Increment3/Documentation/TwitterTags.PNG)


**Bibliography:**                                                                               
https://www.youtube.com/watch?v=WdfStRynCLw                                                   
https://developer.twitter.com/en/docs/tweets/search/api-reference/get-search-tweets                                 





