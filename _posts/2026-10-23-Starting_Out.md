---
title: Starting Out
date: 23 October, 2026
---

These are our notes from our first couple times meeting and from when we met with Dr. Shawn Graham.

## 1. fill out the spreadsheet
- 25 museums
- Manitoba and Ontario (our two home provinces - are they similar in their approach? What are their approaches? - We will compare 2010-2015 VS 2020-2026
June 2015 we see TRC commission recommendations
Canada signs onto UNDRIP as an act of law in 2021
search the internet archive for older policies
can include older policies in with newer ones
Noone has done this (that we know of) so our project is a broader sweep of info that other historians could pick up on and do a deeper study

## 2. Talk to shawn about next steps

Potential next steps
Turn sheets into dataset through nodegoat
Topic modelling could be useful
Use wget to make findable
Ask shawn for strategies for searchability that we could use here


## Potential ideas if we can:
Lets see if we can do topic modelling for UNDRIP and for TRC reccs…
Would need to do for 2010s Manitoba and ON and for 2015+ Manitoba and ON

## Shawn’s reccs: 
pay attention to when people update things - WHY?
With a file of URLs, can use wget (sadie’s tutorial next week)
Look at size of file, could group policies simply by size as a first level proxxy for how well developed they are
Amazing what you can see just by counting words
May decided some key words or short phrases we expect to see in every museum. Might do “key words and context” to see what coming up over and over, and what have in common
Like repatriation could be a term
We don’t have to really write code except for wget mayhaps
Heurmenitic cycle
Voyant tools is a web toy, fairly sophisticated 
Feed it text files, if name in logical progression (maybe its chronological starting with date and name of museum), means when computer sorts alphabetically, chronology is implied
Voyant defaults to alphabetical organization
If makes graph, will implied chronological
Then can explore with different tools and use export function to explore
One of the tools in there is a topic modelling tool…can run for  10 iterations and see what changes each time
Also point of diminishing returns but
With wget we will make sure there is “no parent” 
Shawn also reccs we look at term frequency and inverse document frequency - the inverse of topic modelling. Will look at all documents and highlight unique words that otherwise dont show up in the corpus
Shawn could walk us thru this

Online resources:
Melanie walsh: intro to cultural analytics
Shows how to do variety of text analyst type things
Has github 🙂
(https://melaniewalsh.github.io/Intro-Cultural-Analytics/welcome.html)
She talks about term frequency and inverse document frequency
Lauren Klein 
Repositories on github 
Subfolder called notebooks in recent classes
Talks about loading data in, doing term frequency and inverse document frequency
She has workbooks to teach you these. Can be loaded directly into collab
(https://github.com/laurenfklein/dsci340-fall26/tree/main/notebooks)


Miriam Posner (https://miriamposner.com/classes/dh201w19/tutorials-guides/text-analysis/messing-around-with-the-topic-modeling-tool/)
Has texts on how to interpret topic modelling
The datasitters club
CAN DO IF WE HAVE THE TIME :)!



## Shawn’s next steps
Get all data into folder as indiv text files
Have names be meaningfully chronological
Upload into voyant and explore what diff tools offer you
If at that point topic modelling makes sense, start exploring better tools for topic modelling 
For example, “the topic modelling tool”
If we get to this point in voyant where we have terms and we can look at individual docs and we’ve played with a lot…. We make choices about what level of resolution we are doing this at 
→ Maybe we decide we using the entire collections doc because it should be read together… maybe we decide we do in 250 word chunks…. Have to defend why we are choosing what we are choosing
Make our choices explicit and clear
Maybe we do a network visualization 
Maybe we do a heat map
Maybe we explore a specific set of words that turning up in particular chunks to their conclusion
Topic modelling would decide the chunks if we tell it to. If we decide to chunk it up according to subsections of our selection, we’ll need to do that manually ex, broken up by subsection, there 10 rom documents (for example). 

## MAKING PDFS INTO TEXT FILES
If have OCR, can simply copy and paste
If not, see if can write code to help us take the text and turn into text file
Canadiana simple OCR approach…. Ask Shawn for help!


