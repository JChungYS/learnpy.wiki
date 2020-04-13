# March 27, 2020

I tried the Standford Course of NLP, years ago, got started with RE -- regular expression and got the couple lesson done. Then, the rest is too difficult the learning curve is very deep.
Then I tried Andrew Ng's deep learning with Standford, which is still quite difficult.
Then I tried Andrew Ng's deeplearning.ai. I got it through and got all the requirement done, but just not got a cert.
Then I got a cert of Tensor Flow in practice.
Later I found fastai from MIT's deep learning course(2020)
I like fastai and the community.

Struggle with FastAI:

1. GPU or not GPU, that is the problem and I'm in the cloud.
There are so many choices of Jupiter notebook, Ipython, Collab, Gradient, Linux or not Linux. I got stuck most of the time. In addition the choice of Fastai2 and fastai, course 3 or waiting for course 4.

2. I tried running lesson three the 'planet' notebook, it took 50 minutes to run a cycle. Thus, run that notebook need 10 hours. I am using a virtual machine with ubuntu 19.

3. It's good to learn more about PyTorch and Tensor flow.

4. It's very helpful for FastAI's top-down approach, do the job and then try to figure out how to get the job done, learned by doing. I found that is very helpful or at least fit for me.

5. I found Scott Page's book "Model Thinker" and the revision of my mathematics from Goodfellow's deep learning book
help me a lot, and shift my mindset from a not-too math people to a data scientist mindset.

6. Try to save the data in different cloud platforms and figure out which direction is which can be rather painful -- I tried Win 10, then I tried VM Virtualbox(ubuntu 19).

7. It requires your knowledge/experience in python as a starting point. It pushes me to learn more than just deep learning and/or ai but also about:
a. git, b. jupyter notebook/Ipython, c.cloud computing/Collab, d.conda, e. and a number of ways of doing things and different resources 


# March 30

Just browsing through fast.ai lesson 4 video.

Focus on the movies database, using wiki corpus as a model, transit learning
The chart and the introduction the key-terms introduce around the end.
break down the learn/model into smaller pieces with the following terms.
(weight/parameter, loss, metric, 
Bonus: Learn a bit more about ctag.

Read a bit fastaibook, got problem downloading IMDB. 
try start with nlp_nb
graphviz not installed. OK. I need to walthru:
https://forums.fast.ai/t/fastai-v2-code-walk-thru-1/53940
noon time now. 

Found a good article about FASTAI(Feb 2020): https://www.mdpi.com/2078-2489/11/2/108/htm

# Mar 31, 2020

Yesterday, run the IMDB notebook, halfway. Watch the video of fast.ai lesson 4, more theory. Fastai2 is for people would like to contribute. I would like to contribute, but I got stuck there, sth like g...viz not installed. Not try to start from the first one, but go ahead and start to somewhere else. 
I also got a problem running the course 3 notebook of IMDB, it took me too long. The computer went to sleep mode when I went to do something else. The accuracy jump to something 0.29. Then, I run another 10 cycles, it disconnected after 2nd cycles, every cycle it takes about 50+ minutes. Sometimes I confused the figure about with or without GPU. Yes, that can be rather frustrating.
What I am planning to do, is try to run locally and set my computer power mode of keep running. I tried to keep learning more about theory in lesson 5. 

# April 3rd, 2020


I found course version-4, tried working on it. Then I found it need fastai2. Then I went back to course version 3. I started playing with the code. Setup colab is essential -- mount google drive, save a copy, run the !curl command, set run in GPU. Click-ctrl the definition seems not working in colab. The shortcut keys in Jupyter notebook are different from colab. You don't need to install the package in colab, you may need to work more on jb. OK. I will try to learn more about  dogs and cats. I think Jeremy is right, be familiar with the first three lesson can be very crucial to move forward.

Resnet34: loss_rate a bit less than - 0.07
Resnet50: 

epoch	train_loss	valid_loss	error_rate	time

0	0.726337	0.338117	0.108254	02:10

1	0.498523	0.260563	0.077808	02:09

2	0.410364	0.227800	0.072395	02:13

3	0.327849	0.201676	0.066982	02:12

4	0.264710	0.191310	0.058863	02:12

5	0.174412	0.157163	0.045332	02:13

6	0.125871	0.135939	0.043302	02:10

7	0.132727	0.129847	0.040595	02:10

Even better, after unfreeze, loss-rate: 0.0365
---
Try running MNIST fashion code from TF tutorial to Fastai NB. The input and output of the model are different. Then, I tried MNIST fashion code from MLMastery, end up 3 dim out, but they require 4 dim. I just found one block is missing. It's is very difficult to keep track of which notebook is which since I have been trying different things around.
The coding practice is not successful, but still a very good learning process.
PM
Try using the code from MachineLearnMastery.com and try to run in Jupiter notebook in my local machine or colab. Both are not successful. Thus, running copied codes from one source to a different platform and environment can be challenging.
https://machinelearningmastery.com/how-to-develop-a-cnn-from-scratch-for-fashion-mnist-clothing-classification/

--
# April 6, 2020 Got Stuck, going for GCP

I got stuck a few days ago, as I found out collab is not working with widget.

I have been trying different machines and platforms, fastai, fastai2, in colab, ubuntu in virutal box in win10 and also Conda in Win10 of my notebook with 1050Ti . I also tried gradient.
 
The following are the lessons that I learned are going along with the mainstream, especially for a beginner, like me. 
1. Looking for a different platform, comparing the pricing of different usage, different degrees of setting it up, etc .... 
can take you a lot of time.  
2. Use ubuntu in Vbox seems to be a good option for me. Window is useful with excel in the later lessons.
3. Use Google Cloud, most people using it and quite likely have longer support, got $300 quota-free. 
4. Following what the developer is using can be a safe path, but that is against the keep trying and innovative principles. Try to figure out your mind, which way you want to go, swaying back and forth get you to nowhere.
5. I am setting up my GCP and hoping and waiting for the approval of my instance, it will work fine.
6. For browsing through the notebook occasionally, I think colab can still be good free resources.

# April 10 FastAI2 is working!

Last couple days set up GCP, and not able to find the resource n2d-highmem-8 machine with Tesla P100 Accelerator as fastai forum suggested. I learned more thing about: gcloud compute list machine-types(accelerator-types) . I also started learning from the mini-course in Kaggle, etc ... 
Found in forum that people can work on Fastai 2 with Kaggle and Collab.
I tried my ubuntu vbox in Win10. The screens became smaller after I change memory of some other setting in the vbox setting. 
Anyay I will try working on fastai2. Got some problem with the test of nb_dev_test, or something like that. It was fixed after reply of a good guy from FastAi. Some error after the test, but it is ok to run the nb in fastai2 with the fastai2 environment in Win10, according to the setup instruction. Come across something gvizgraph and azure,  !pip install fixed the first one, but second one, cannot install the whole azure, and I don't need to just install the specific one as the error message shown. It went well until the cell of first training, with the following error:

RuntimeError: cuda runtime error (801) : operation not supported at C:\w\1\s\tmp_conda_3.7_100118\conda\conda-bld\pytorch_1579082551706\work\torch/csrc/generic/StorageSharing.cpp:245

Just figured out pytorch 1.4.0 and pyvision 0.5.0 is not working with Window, installed again and it takes some time.


# April 13
As a newbie learning in the transition between FASTAI and FASTAI2 along with COVID19 issues is not that easy. Setting up the environment can be a very frustrating experience. BTW, I don't have one year python coding experience, but fastai point me to different directions to learn a lot of new things like kaggle, spacy and some very practical issues and etiquette being involved in a community. I am still learning. I think the FASTAI community is very forgiving. I am very gracious to find out the course using Collab: a walkthrough by Zachary Mueller.
https://forums.fast.ai/t/a-walk-with-fastai2-vision-study-group-and-online-lectures-megathread/59929

I just started and would like to see how far I can go. Thanks. Zachary.


