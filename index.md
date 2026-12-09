# Howdy! Welcome to the Project
CLCV3000 - Personal Digital Archaeology Project | Ella Dawson | December 7th, 2026

## Introduction
The goal of this project is to practice digital archaeology skills and ethics in a real-life example of our creation. 
For this exercise I chose to focus on the ways in which we leave our marks on our landscape, more specifically how the marks which we leave link us together.
My focus for this exercise turned to the engineering community of Carleton University with whom I am well acquainted but not an active participant in.
My "Artifacts" for this assignment consist of images of what the community refers to as flight suits and I engaged with my roommates (both engineering students) as my community link, perhaps similar in idea to advocates from descendant communities.

## Tools and Methodologies
[Images](data/images.md) with engineers wearing their flight suits are collected from social media. I started by taking screenshots of potentially useful images and then assigning each suit within them a number (1-42), this dataset was later shrunk due to legibility issues [see images here](data/isolated-suit-images.zip). 
Once the suit data was collected I used a [table](data/flight-suit-data.csv) to input the presence of different patches and bandanas. Most of this was done using observation and recording with certain help being offered from my engineering roommates where I found patches illegible.
I then used a [colab](tools/colab-notebook-link.md) to transform the data into a series of plots and tables which helped me to read the similarity between each suit.
At this point I opted to rename the suits a [legend](data/legend.md) has been created.

## Data
Raw data is available [here](data/Photos-pulled-from-Ceng-Frosh-Facebook.zip) and [here](data/isolated-suit-images.zip).

I reviewed a total of 24 flight suit artifacts recorded in digital image format.
I was able to identify 61 different patches and bandanas across my available dataset, however I note that I was only able to read 33% of the patches visible on each suit. All of this data was entered into a table [found here](flight-suit-data.csv). 

## Findings
1) Community
   a) Highly Similar Suit Pairings
I found two pairings of flight suits which had a high similarity E & Q (Jaccard index: 0.8) and W & X (Jaccard index: 0.58). These higher degrees of similarity suggests that the owners of these suits likely spend higher amounts of time together and may be closer socially. To back up this conclusion I note that suit X and W are my roommates Jill and Shauna respectively, the high similarity in their suits is due to their close relationship, they often attend the same events and work on the same teams, they also sew patches onto their suits together. From this I can infer the owners of suits E and Q are likely closely related to each other, perhaps friends or roommates.
<img width="1477" height="1389" alt="heat-map-similarity-array" src="https://github.com/user-attachments/assets/8be296ef-8541-473f-a5e7-73e08c042ce7" />

   b) Groups
Through a community model my code identifies 7 distinct communities of close relation within my dataset. S-centric which was the most tight-knit and tied for the largest community. This is a vast difference from suits F and G which do not have any connections to  a community above the designated threshold > 0.20. I also note that pairs like E & Q are connected within broader communities as well, they are not isolated in their own community as W & X are.
<img width="1189" height="1190" alt="communit-colour-coded-network" src="https://github.com/user-attachments/assets/7d27f265-97ee-4b8f-9701-d8dd79acfe2c" />

2) Popularity vs. Uniqueness
There is a variety of patches identified (61 total) but a number of these are repeating to me this suggests a significance of these patches to being a part of the group. These images could have status symbols associated or a community value which they communicate.
<img width="602" height="160" alt="image" src="https://github.com/user-attachments/assets/b7ade798-6a78-4111-995d-3d5e5be67aef" />

There is also significant evidence to suggest an encouragement of diversity, there are a number of patches which I identify as only appearing once in the dataset. I also noted a number of suits within my dataset had alterations to their colours or other additions which did not fit within my defined schema for analyzing them, however I did keep these personalizations in mind and they back up my inferred conclusion that the suits are not only status symbols which fit within the group and encourage community but are also personal adornments which are diverse based on the personality and interests of the wearer.
<img width="602" height="240" alt="image" src="https://github.com/user-attachments/assets/5b9ec499-5e19-4907-9f81-52cc77ce7e0e" />

3) Name-droping degrees
I found while reviewing my data only aerospace engineering patches are documented, this is something I found intriguing because I know other specializations of engineering exist however they don't appear to have the same explicit definition and presence within the dataset. This could be due to my smaller dataset or this could be a behavioural note, perhaps aerospace is the more popular major or perhaps aerospace has different conventions which encourage more direct display of their degree - this could be explained by pride in their specific major/community.

## Paradata
Access the [Paradata](paradata.md).

## Exercises
- [Exercise01](exercises/01-Jaccard-Index.md)
- [Exercise02](exercises/02-Betweenness-Centrality-Community-Diagrams.md)
