## Due March 14th at [updated] 11pm

## Submission Instructions:
* Email Xiao a the report PDF by the due date (one per team).
* Separately, and individually, submit a peer grade evaluating your partner's performance on this task through [this link](https://goo.gl/forms/eQIR1XljmVzbICmB3).

* This is a team (pair) submission. You can pair with whomever you wish. Note: for assignments 2 and 3 you will be asked to pair up with a different person, so take that into account. 

* If you want, you can receive feedback on your idea if you email Xiao or Mor **by March 7 5pm**, but you should not wait until then. 

## Assignment Description

The goal of this assignment is to make you familiar with using connective media personal data, using APIs. The emphasis is not on creating interactive applications (although that would give you extra points). The emphasis is also not on doing a lot of data analysis — that would be part of Assignment 3. 

Instead, you are asked to create a social exploration service: a service that can summarize, compare, filter, rank, extend, or do other actions that enrich the information you get from connective/social media services in an interesting way.

### Requirements
* Must get user credentials (via OAuth) from a multiple users authorizing you to access data in at least one service or resource. 
* Must perform some interesting augmentation, summarization or other actions for each user’s data. To give some examples for such actions:
    * Getting a user's set of Twitter followers and their connections, running community detection their followers, and getting Pinterest images that best match each of these community. 
    * Looking up all of a user’s Facebook photos and creating a list of how many photos are tagged with each location; getting tweets from that location.
    * Finding all the user’s Instagram posts and ranking them by popularity (e.g. number of likes and comments), along with the NY Times' most popular headline that day when each picture was posted.
    * Getting a person's Facebook posts, extracting references to topics that appear on Wikipedia (e.g. ``hillary clinton'') and providing a table of how many time the person posted on each such topic.

* You are required to:
    * Use two or more different APIs together (e.g. Pinterest and Twitter, Tumblr and Facebook, Wikipedia and Snapchat)
    * At least three different API **endpoints** (e.g. user search from Twitter, timeline from Twitter, blogs endpoint from Tumblr).
    * Data at the scale of at least 1,000 objects across these different types (e.g. 500 Twitter followers, 4000 tweets and 500 blogs; or a person's 300 Facebook posts, 450 friends who posted on them, and 300 Wikipedia topics mentioned).
    * Connect the content items from the different APIs in an interesting way, similar to the examples above (e.g. **not** like "here are the times of day I posted on Facebook and on Twitter").
 
* The submissions should include:
    * A report (details below)
    * An interactive online application (not required, bonus points)

* Report requirements
   * The report should include a short explanation of what the application is doing, what APIs and endpoints are used, and how they are used; what analysis is done and how.
   * The report should include the summary output of your service for at least 5 individuals. 
   * (optional) the report should link to your application/service, in a format that can be easily opened and not require any specific app installed, where anyone can log in using OAuth to get their results. 

Your code could use one of the platforms discussed in class: Twitter, Tumblr, Facebook, Pinterest, LinkedIn or others. For your second platform you can use any other connective media API. 

**Be gentle**: many platforms have limit on the number of API calls that can be made from a single server machine (especially Twitter). Your service should respect the limits. If you are building an interactive service, make sure it does not fail because of API limits.
 
## Allowed Reusable Materials
You are allowed to use any piece of code from external sources (e.g. Github projects) in your work as long as you create **significant and original** new code. In other words, it is OK to do “cut and paste programming” for pieces of code such as getting and storing a user’s offline access token, OAuth, existing API libraries etc. It is required, though, to add your own original analysis to the data that is significant and performs a task that is significantly different than the code you borrowed from. Make sure to:
* Appropriately cite the original code (add a comment in all relevant code files, and include citations in your submission).
* May sure use rights for the code are appropriate (if you want to use the same code in your Social Media application).

## Sample submission from last year

Note that last year the report's requirements were slightly different but [this paper from Hannah and Thomas](https://confluence.cornell.edu/download/attachments/340913430/Hannah%20Thomas%20report.pdf) will give you a good example of the expected service/application to be build.

## Some resources (in Python):
Twitter: http://www.tweepy.org/

Tumblr: https://www.tumblr.com/docs/en/api/v2, https://github.com/tumblr/pytumblr 

FB:  https://facebook-sdk.readthedocs.io/

Instagram: https://www.instagram.com/developer/, https://github.com/Instagram/python-instagram

Apigee: https://apigee.com/providers


