Optseq Homepage
https://surfer.nmr.mgh.harvard.edu/optseq/

Some good examples here:
http://andysbrainblog.blogspot.com/2012/09/optseq-and-event-related-designs.html

Another good tutorial here:
http://openwetware.org/wiki/Beauchamp:RandomStimulus

If you want to run this locally, download it here:
https://surfer.nmr.mgh.harvard.edu/optseq/
And look at this example script for reference: writeOptseq.txtwriteOptseq.txt
DetailsDownload1 KB


NB: Make sure you have FreeSurfer downloaded when you run this!

Ok, on to the real tutorial! Here's an example that shows you how to run optseq on mindhive
Let's say you want to code up an event-related fMRI experiment that
lasts a total of 6 minutes (360 seconds) for 1 run
has 4 conditions, Cond_A, Cond_B, Cond_C, and Cond_D, that are categorized in the following way:

Cond_A
Number of items: 10
Duration of each item: 5 seconds

Cond_B
Number of items: 5
Duration of each item: 6 seconds

Cond_C
Number of items: 10
Duration of each item: 5 seconds

Cond_D
Number of items: 5
Duration of each item: 6 seconds



In order to code the experiment, you need to know the onset time of each item, as well as the onset time of fixations between each item. Optseq searches through several possible condition orderings and gives you the most optimal ones. You need to specify several arguments when running optseq. Let's go through them one by one (more details here: http://surfer.nmr.mgh.harvard.edu/optseq/optseq2.help.txt).

**--ntp Ntp**
This is the number of time points to be acquired during the scan.
It's most likely the duration of your experiment in seconds divided by the TR (2).
In our example, Ntp should be 360/2 = 180


**--tr TR**
The amount of time between functional volumes in seconds.
It's most likely 2, which we will use for this example.


**--tprescan**
Time before the acquisition of the first volume to be processed to begin stimulation (seconds)
It's most likely 0 if you don't want to show anything before starting the scan


**--psdwin** PSDMin PSDMax <dPSD>
PSDMin: minumum time of the post-stimulus delay
PSDMax: maximum time of the post-stimulus delay
dPSD (optional): sampling interval within the window (defaults to TR if left blank)

If PSDMin is 0, then the stimuli can be presented immediately one after the other.
For our example, let's set PSDMin to 0 and PSDMax to 12

**--tnullmin** 
Minimum inter-trial fixation time

**--tnullmax**
Maximum inter-trial fixation time

**--ev label duration nrepetitions**
This is where we define our events. You can specify as many of these as you want. You should have one for each condition

**label**: Just a text label. This should be a descriptive name of your condition.
duration: the number of seconds that the stimulus will be presented; it should be an integer multiple of the dPSD
nrepetitions: the number of times that this event type will be presented during the course of the run

Note: Do not include the null stimulus as an event type.
The total stimulation time must be less than the total scanning time!




**--nkeep nKeep**
Optseq searches through a bunch of possible orderings and will give you the best nKeep ones
If you want 6 condition orderings, nKeep should be 6



**--o outstem**
outstem is simply the the prefix of the .par files Optseq will generate (more on this later)
Call it something simple like ORDER



**--nsearch Nsearch**
Optseq will search orders over Nsearch iterations and keep the best ones.
Basically, the higher this number is, the more optimized your order is likely to be.
Don't make it too high, because then it will take forever to run.
An Nsearch values of 1000 should be more than enough.



**Example command:**

./optseq2 --ntp 180 --tr 2 --tprescan 0 --psdwin 0 12 --tnullmin 2 --tnullmax 12 --ev Cond_A 8 10 --ev Cond_B 6 5 --ev Cond_C 8 10 --ev Cond_D 6 5 --nkeep 6 --o ORDER --nsearch 1000



This will create several text files in your current directory. The ones you are interested in are the paradigm files

ORDER-001.par
ORDER-002.par
...

PARADIGM FILE FORMAT
This format has five columns:

time (s) <br /> 
numeric event id <br />
event duration (s) <br />
a column of 1's (I don't know why; if anyone does, write it here) <br />
event label <br />


A numeric id of 0 indicates the Null Stimulus (you probably want to show a fixation cross during these)