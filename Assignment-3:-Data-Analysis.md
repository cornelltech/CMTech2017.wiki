
## Due Date: May 10th, 1pm [UPDATED]
### Class presentations: May 2nd, May 4th

## Submission Instructions:
* Email **Xiao** a single PDF with a printout of your [Jupyter](http://jupyter.org/) notebook. Your submission should include an overview, an explanation of what analysis is being performed at each step, the code for it, and the output (see requirements and examples below).

* This is a group (pair) submission. Note: you cannot pair with someone you worked with on assignments 1 or 2.

* If you want, you can receive feedback on your idea by April 28th.

## Assignment Description

In this assignment, you are asked to analyze connective media data in an interesting way to find (or look for) evidence of one of the theories, themes and topics we covered in class this year. 

The goal of this assignment is to demonstrate your ability to analyze connective media data and think about the concepts and ideas we discussed in class. The emphasis is not on the type of statistical analysis, or the visualizations (although sophisticated but justified approaches there would give you extra points). The emphasis is on connecting themes, topics and theories we covered in #PsySocial and #IntorCM to real-world data. As you do it, you are expected to analyze and process a significant amount of data, and present the results in an visual, effective and understandable way (as much as one can do that in an Jupyter notebook).

Your analysis can take any form, although simple (but effective) descriptive analysis should suffice. You may apply more sophisticated statistical analysis, modeling or prediction tools to the data if you wish (e.g. from your data science class), but it is not required. 

### Requirements
* Include an abstract, clearly explaining the connective media theory you build on and the proposed connection to the data. 

* Include a description of the dataset and when/how it was retrieved. Use a dataset that includes at least 10,000 data points.

* Perform multiple types of analysis on that data, and present the outcome in a number of clear and well-explained figures. You probably want to explore at least two or three key variables and their relationship to each other, or develop new features that are derived from these variables and use them. Think: what is your unit of analysis (a person/user? an article? some well-defined group? A beer?) and what question would you like to ask about it that relates to CM/PsySocial?

* Presentation: you will present your project in class on the dates specified above. Each team's presentation should take 8-10 minutes; 10 minute limit sharply enforced. In your presentation: 1) Provide background: human/social motivation for your study, the high-level research questions; 2) Introduce the service and dataset you looked at; 3) describe how you addressed the questions with the data, and talk about the results; 4) if there is time, talk about extending the study e.g. with additional analysis or other datasets.

### Grading criteria

The following criteria will be used for grading this assignment:

   * Use/explanation of Connective Media Theory
   * Dataset choice and description
   * Correctness of analysis
   * Clarity/appropriateness of visual presentation
   * Class presentation

#### Tip
Make sure to explain the figures and analysis well. Here is how you may want to explain a figure in a writeup or presentation: Refer to figure; what does it demonstrate; what is the data; explain axis; pick a particular point and explain it; deliver the takeaway. For example: "Figure 2 depicts the divergent characteristics of Flickr use by male and female users. The data is from our Flickr dataset described above. The chart compares two categories, photos and contacts (on the X-axis); the count of each is represented on the Y-axis. For example, the left-most bar shows that male users have an average of 213 photos on Flickr. The figure suggest that while male users are slightly more active in photo uploads, they make much more use of the contacts and Flickr’s social network than female users."

#### Tip
Make sure you create the *right* visualization -- *think carefully* about how to show the data using a correct chart type, x- and y-axis.  

### Allowed Reusable Materials
You are allowed to use any piece code from external sources (e.g. Github projects) in your work as long as you significantly and originally modify the analysis. In other words, it is OK to do “cut and paste programming” for pieces of code such as getting, storing and aggregating data. It is required, though, to add your own original analysis to the data. Make sure to appropriately add a reference the original code.

### Resources and Datasets
You may use any data you wish — existing data, data you retrieve from the Web using an API (or by crawling, say, Reddit or Flickr). Here are a couple of resources and pointers to datasets. Note that some of these datasets are not "connective media", and you'd need to use some together with some other data (e.g. from social media) for this assignment. You can also obtain your own data e.g. by crawling the Web or developing new dataset.

   * [MovieLens](http://grouplens.org/datasets/movielens/)
   * [Scratch Dataset](http://www.nature.com/articles/sdata20172)
   * [Stanford SNAP, networks and more](http://snap.stanford.edu/data/)
   * [Inside-R list of datasets](http://www.inside-r.org/howto/finding-data-internet)
   * [CrowdFlower Datasets](http://www.crowdflower.com/data-for-everyone)
   * [Beer reviews, 50,000 of them in a json file](http://jmcauley.ucsd.edu/cse255/data/beer/beer_50000.json)
   * [Digging into Data](http://diggingintodata.org/repositories)
   * Government data: [census](http://opportunity.census.gov/), [DataUSA](http://datausa.io/)
   * [NYC Open data](https://nycopendata.socrata.com/)
   * [Fragile Families Challenge](http://www.fragilefamilieschallenge.org/) (*2.5 bonus points* if you meaningfully use this new dataset)
   * [Yahoo News Annotated Comments Corpus](https://webscope.sandbox.yahoo.com/catalog.php?datatype=l&did=83) (see description [here](https://yahooresearch.tumblr.com/post/159942008511/researching-the-definition-of-good-online), also see [other Yahoo datasets](https://webscope.sandbox.yahoo.com/))

### Examples from previous years
 
* ['Meforming' on AirBnB](https://confluence.cornell.edu/download/attachments/340913430/Harrison%2C%20Hannah.pdf)
* [Nudges among Amazon Movie Users](https://confluence.cornell.edu/download/attachments/340913430/Thomas%2C%20Hsiao-Ching.pdf)


### Some Inspiration: projects and resources

* [The projects](http://snap.stanford.edu/class/cs224w-2013/projects.html) in a much-larger-in-scope project in a Stanford class can provide some inspiration.
* [America's Best Burrito](http://fivethirtyeight.com/features/americas-best-burrito/).
* [D3](https://github.com/mbostock/d3/wiki/Gallery).

#### Research papers that can serve as inspiration
   
* Shahaf, Dafna, Carlos Guestrin, and Eric Horvitz. [Metro maps of science](http://www.cs.cmu.edu/~dshahaf/kdd2012-shahaf-guestrin-horvitz.pdf). (KDD 2012).
* Grinberg, Nir, Mor Naaman, Blake Shaw, and Gilad Lotan. [Extracting Diurnal Patterns of Real World Activity from Social Media](http://www.nirg.net/papers/grinberg-icwsm2013-extracting.pdf). (ICWSM 2013).
* Kittur, Aniket, Bongwon Suh, Bryan A. Pendleton, and Ed H. Chi. [He says, she says: conflict and coordination in Wikipedia](https://www.researchgate.net/profile/Ed_Chi/publication/200772986_He_Says_She_Says_Conflict_and_Coordination_in_Wikipedia/links/09e4150f999ef88a15000000.pdf). (CHI 2007).
* Chancellor, Stevie, Jessica Annette Pater, Trustin A. Clear, Eric Gilbert, and Munmun De Choudhury. [#thyghgapp: Instagram Content Moderation and Lexical Variation in Pro-Eating Disorder Communities](http://www.munmund.net/pubs/cscw16_thyghgapp.pdf). (CSCW 2016).
* Hodas, N. O.; Kooti, F.; and Lerman, K. [Friendship Paradox Redux: Your Friends Are More Interesting Than You](http://arxiv.org/abs/1304.3480) (ICWSM 2013)
* Funda Kivran-Swaine, Samuel Brody, Mor Naaman. [Effects of Gender and Tie Strength on Twitter Interactions](https://people.jacobs.cornell.edu/mor/publications/thegoods/KivranSwaine_1stMonday_EffectsGenderTwitterInteractions.pdf) (First Monday)