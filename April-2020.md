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
Yes improved loss rate with Resnet50 model, from 0.07 to 0.03. The training time is less than 2 minutes per cycle. I ran first time 4 cycles with the above result. Surprising running another 6 cycles, with very high loss rates from 0.79 to 0.9. Hmm, need to try more.(10:59 a.m. HK time) How does the code: the learn.load('stage-1') matter?

I shared in the fastai forum in replying/discussing, what should we do while we are waiting for the training result. I think browsing forums and helping with the ai community can be one, looking up some terminology and code can be another. I suggested using a tomato timer or Pomodoro timer. 

# April 14, 2020
So far for fastai2, Mueller's Colab resolution is working well for me.
With the following Error message, while !pip install:
```
ERROR: torchvision 0.5.0 has requirement torch==1.4.0, but you'll have torch 1.3.1 which is incompatible.
Installing collected packages: torch
  Found existing installation: torch 1.4.0
    Uninstalling torch-1.4.0:
      Successfully uninstalled torch-1.4.0
Successfully installed torch-1.3.1
Collecting torchvision==0.4.2
  Downloading https://files.pythonhosted.org/packages/9b/e2/2b1f88a363ae37b2ba52cfb785ddfb3dd5f7e7ec9459e96fd8299b84ae39/torchvision-0.4.2-cp36-cp36m-manylinux1_x86_64.whl (10.2MB)
     |████████████████████████████████| 10.2MB 17.3MB/s 
Requirement already satisfied: numpy in /usr/local/lib/python3.6/dist-packages (from torchvision==0.4.2) (1.18.2)
Requirement already satisfied: torch==1.3.1 in /usr/local/lib/python3.6/dist-packages (from torchvision==0.4.2) (1.3.1)
Requirement already satisfied: pillow>=4.1.1 in /usr/local/lib/python3.6/dist-packages (from torchvision==0.4.2) (7.0.0)
Requirement already satisfied: six in /usr/local/lib/python3.6/dist-packages (from torchvision==0.4.2) (1.12.0)
ERROR: fastai2 0.0.16 has requirement torchvision>=0.5, but you'll have torchvision 0.4.2 which is incompatible.
Installing collected packages: torchvision
  Found existing installation: torchvision 0.5.0
    Uninstalling torchvision-0.5.0:
      Successfully uninstalled torchvision-0.5.0
Successfully installed torchvision-0.4.2
Collecting Pillow==6.2.1
  Downloading https://files.pythonhosted.org/packages/10/5c/0e94e689de2476c4c5e644a3bd223a1c1b9e2bdb7c510191750be74fa786/Pillow-6.2.1-cp36-cp36m-manylinux1_x86_64.whl (2.1MB)
     |████████████████████████████████| 2.1MB 31.9MB/s 
ERROR: fastai2 0.0.16 has requirement torchvision>=0.5, but you'll have torchvision 0.4.2 which is incompatible.
ERROR: albumentations 0.1.12 has requirement imgaug<0.2.7,>=0.2.5, but you'll have imgaug 0.2.9 which is incompatible.
```
Got a notice: "Session crashed with unknown reason", but it is still working with good speed running test, each cycle less than 2 minutes for the pet notebook.
Observation:
fit_one_cycle(4) -- error rate as good as 0.075, after unfreeze error rate 1.3.
train loss 0.02 higher than valid loss.
3	0.273612	0.256866	0.075778	01:08
After unfreeze:
3	0.308345	0.407288	0.130582	01:12
with LR - (1e -6, 1e -4)
0.177053	0.242295	0.071042	01:14


learn.load('resnet50')
learn.unfreeze()
learn.fit_one_cycle(2, lr_max=slice(1e-5,4e-4))

With ResNet50
0.110266	0.216210	0.064276	01:34


Running well with 04_multi_label.pynb with GPU:
epoch	train_loss	valid_loss	accuracy_multi	time
0	0.943884	0.754793	0.637353	00:04
1	0.727121	0.269206	0.917353	00:04
2	0.514347	0.153083	0.946176	00:04
3	0.392439	0.144709	0.947059	00:04
4	0.318968	0.140796	0.948529	00:04
Tried ran without GPU -- which is 30 minutes + for cycle.

# April 16

Running the nb of Mueller's course until:
05_Style_Transfer-checkpoint.ipynb, 
in homework/
```
learn = Learner(dls, net, loss_func=loss_func).load('224')
out of memory.
Even after I changed my BS =2.
Running Tesla T4, rather than P100
```

The resource of P100 is not always available in Colab, Colab-Pro 9.9US/month available in the U.S. Thus, I may need to go back to GCP for a P100 as my next step.


# April 23, 2020 Fastai2 Documentation

Recently I have an overview of Fastai, which includes some like components.

![FastAI2Snapshot](https://forums.fast.ai/uploads/default/original/3X/a/d/ade022149604ac38ecddbe0cb1d85323343997e4.png)


It's good to have a snapshot of the structure. I also posted something that I learned in Fastai Forum, Best Practice Wiki.
Ask questions:
Probably, you can google or some good practice in StackOverflow or somewhere else for general ai practice, programming, etc. If you can think about something very specific for Fastai. Please add more here.

Figure out what is the uniqueness of Fastai and yourself. Good practice by asking questions:

a. How fastai is a good match for you?

b. What is your purpose in learning FastAI?

c. What is your learning rate -Lr?

d. What is your model, cf. ResNet?

e. What is your pattern and rhyme of your learning style?

f. What can be the loss rate of your learning?

g. How do you evaluate the accuracy and ways of validating what you learned?

h. How would you apply a universal approximation theorem in your learning journey?

i. How would you deal with the data and info you get from Fastai?

j. What more questions can be helpful for you and others?

Be inspired by FastAi that we can learn from about learning models and the process of developing AI fast or slow as our own learning journey, which can be extended much further beyond fastai. Thus, Thank you FastAI and the community.