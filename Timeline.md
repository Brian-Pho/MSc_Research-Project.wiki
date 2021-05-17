This page describes my progression through my masters project. Although it's only a summary, the main milestones and achievements are described.

I started this project in September 2021 and as with starting anything, I had to learn a lot very quickly. For the first few months, I was
* Getting access to the systems and servers. This includes NoMachine and WinSCP for remotely accessing the server.
* Managing my schedule with meetings, classes, and deadlines. I had two lab meetings (since I had two supervisors) and a one-on-one meeting with my main supervisor. I was also taking two classes at the time and was TAing an intro psych course.
* Writing scholarship essays for the Borealis AI fellowship and the NSERC CGS-M scholarship.
* Go through a Coursera MRI course.
* Read a lot of literature on the development of intelligence.

After getting access to the server. I started learning the organization of the data and started writing the Matlab preprocessing script. This took some time as the script was very outdated and didn't follow good coding practices. In the meanwhile, I set up this Github repo and prepared for my first advisory committee meeting in January. Near the end of 2021, I set up Anaconda and Jupyter notebook and started generated the functional connectivity matrices for each subject. At the same time, I had just finished preprocessing all of the data. Then I took a few weeks off for Christmas and New Years.

Once I came back, I had to deal with the committee meeting, which went fine. Even though the Matlab AA preprocessing was done, I still had to check that the preprocessing was valid and ensure that the bad subjects didn't slip through. This took some time to manually go through all subjects, both their structural and functional MRI scans. Since I didn't have the cognitive measures at this point, I did some exploratory data analysis using PCA but that didn't result in much.

Once I got the measures, I started to explore the cognitive measures of the dataset, mainly WISC and IQ, using supervised models. Early results didn't yield much so I started work on the hypothesis-driven analysis using the Yeo atlas. This meant I had to generate another set of FCs which took time. 
A few months pass at this point and we came across a PLS paper that predicted age using FC so we tried it on our dataset.

It was successful and replicated the results so well. We then applied it to predict IQ instead of age but that didn't go so well until we did feature selection using mutual information. This was the moment that we finally hit upon good results. With this model, we started digging deeper by using age bins and exploring the connections. That's where I'm currently at.