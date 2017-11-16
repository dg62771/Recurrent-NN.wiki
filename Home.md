1. Neural Network (NN):

* It is a computational graphs whose nodes are figuring units and whose coordinated edges transmit numerical 
  data from hub to hub. 
* Each figuring unit (neuron) is equipped for assessing a solitary primitive capacity (actuation work) 
  of its info. 
* In truth the system speaks to a chain of function compositions which change a contribution to a yield vector.

Example:
![](https://lh3.googleusercontent.com/Xpk0Lg_Io7Un_2f2_2Nmm781llv-vTwbIPT2OyXvC7g63m6dj_wqoFX8ZPZTSZ39nQCC=s159)

The figure shows that there is a perfect roommate which always cooks three kinds of dishes, namely: Apple Pie, Chicken and Burger. 

https://lh3.googleusercontent.com/V8mJnMYGgLfmhGgfl92KaLmLH0sfh7TaMSkmjnaQzBNQtnrTIcriPTvMft9a7gbNviVF=s170

He first looks for weather information, i.e., whether the weather is Sunny or Rainy. If it is sunny, then, he tries to cook Apple Pie and if it is rainy, then, he cooks Burger. So, the input is Sunny/Rainy;the output is Apple Pie/Burger and the transformation function.

https://lh3.googleusercontent.com/ggjTFrXPT9D6hoG0Pb87VmQAinxpQi_r0bWJ7P2AHw60p96NA6_FdAjUBhjqcTT8tjU7Aw=s100

This kind of information can be modeled in the neural network as shown in the above figure.

2. Vectors:

Vectors are nothing but a list of numbers.
This is clear from the below figure.
https://lh3.googleusercontent.com/SfD8GOOc_twMdZa0sVuX-JM4OGVjcULFQ9T2ncp-G4gfXP48d0eLeVynkN59t5ldjlecsg=s170

3. Simple Neural Network (SNN):

This is the simplest neural network where it takes only one input at any timestamp t and gives it corresponding output. This also means that mapping performed here is one-to-one.
Example:

https://lh3.googleusercontent.com/xhKWvPz3x8NQnTwePz0mEPjGyHpsDWQVifXoDGO_NgipB6CAdWhrMVk3MueoLGdzlIdje64=s170

From the above figure we can see that we have two inputs(sunny,rainy) and matrix. Now, we want to perform matrix multiplication to achieve the required output. So, SNN takes only one input at a time.

   Step 1: For Sunny: When the vectors of sunny is multiplied with matrix, then, the resultant is Apple Pie.
   https://lh3.googleusercontent.com/Effgj7nvsCX6aR_dLRuhGa796R-XMY4PkPcsNFHlakUSfdyFF17kWV5urxl99L4ylYSN=s170

   Step 2: For rainy: When the vectors of rainy is multiplied with matrix, then, the resultant is Burger.
    https://lh3.googleusercontent.com/HYcY6k7gg6t1NLRMu6a_SsOZzqsY1rS6IMDx7x1Q5Fdjj7VVZP8gP57p4LMbwbXO49xetKM=s170

  So, finally, we have one-to-one mapping as shown in below figure:
   https://lh3.googleusercontent.com/CVXyag484t0ZiGb-k2sy8avoWxRxNZKfYt1bzmuO094AcfsioxeuR67QEj2ctbdAHN0M3w=s170

4. Sequences:

 Sequences are really everywhere in our world.
 They can be speech in example; action in videos; examples of application could be video summarization, music recognition.
 Apart from these there are also some other examples like forecasting which includes weather, markets, politics. 
 Like in circuits we require combinatorial circuits that take static inputs in time and give outputs in time and to 
 remember what was happening in time, it requires sequential circuits.
 Similarly, we require new kind of machine learning algorithm that is able to learn sequences.

5. Why Not Feed Forward Network?
  
It can be explained with the help of following example 1 and example 2:
Example 1: Classifying the image

https://lh3.googleusercontent.com/LJJ5Msfyla-RW3ihI2k2b4HGBgWJVeCxbxMKESDUqAmBTnG_k1koP5mbf6KERBXuJd2z=s170

From the above figure, we have a NN whose purpose is to classify the images based on the label provided by the user.
So, for any time t it classifies the image elephant and at any time t-1, it classifies the image as dog. But we observe that that there is no relation between the two outputs at time t and t-1 respectively. Using feed forward network we can't find the relations as it doesn't have any information of the past.

Example 2: Reading a book

https://lh3.googleusercontent.com/-Fvktn8YkSKVx8ddXFCgbRauLixsJ9eVC2o2ySKLQM-i4fgDBLvBTozCIOWeZ0qIj7o0Jg=s170

From the above figure, we see  that there a person is reading a book and in order to understand the coming pages, he needs to understand the meaning of previous pages. But using feed forward network it is not possible because the outputs at time t+1 has no relation with the outputs at time t-1, t, t-2 respectively. 
So, the outputs are independent of the previous ones.

6. Recurrent Neural Network (RNN):

Example 1:

https://lh3.googleusercontent.com/Infb79FNdtPVhie4YkUTpPi3T8DpshZKMDyjXRYugq8at_GpJKDY7I-oh67zWt3JKK9p=s170

From the above figure, we see that, when an input is being fed to the network at time t-1 and its corresponding output is produced at time t-1. Similarly, when an input is being fed to the network at time t and its corresponding output is produced at time t alongwith the output of time t-1 is taken as an input for the NN at time t. This process continues.
Finally, we may say that the output and input are same or the output is feed back to the NN as input and the loop that it takes is called as feedback loop. The output represents the generalized form.

Example 2: GYM

https://lh3.googleusercontent.com/64RHQv1yq9t8KzMPHylG-Li7pgOADt9tRDZKcLug8_8s8Pp_RPH1FMfeEfsyCYMXxUA7bLM=s170

From the above figure, we take an analogy that suppose a Gym trainer fixes your schedule of doing exercises and the exercises are repeated every third day.

For the first I do shoulder exercise;second day -> biceps exercise; third day -> cardio exercise.

To model this information, I need a NN which takes Day of the Week, Month of the year and Health status as inputs and its corresponding outputs are the name of the exercise.

https://lh3.googleusercontent.com/lmSqtFf8Kldkg1mzHmj4_Lq17CIbzCYGlS9BH62a-fKPEwaCf7LxiPxyS-97Ea1lk5av=s170

Suppose I hadn't went to the Gym for 2-3 days and I want to remember that which exercise I did on the second day, then, I need to remember the information of the previous ones. This is only possible through RNN. 

7. Recurrent Neural Network (RNN)- Vectors:

This type can also be expressed mathematically in terms of vectors. RNN basically combines the previous information along with the new information and tries to predict the type of exercise as output as shown in below figure:

https://lh3.googleusercontent.com/9J2CREE_rUbs1HNRxInjTFPXMIjqJIl7BwUEbNE7BzODBmooGXB7w0fr7o2IXbKgXm7v=s153

8. Simple RNN:

https://lh3.googleusercontent.com/BY2GDfK8nYPaFU_L5uIYIygUxtKQAsHx6gCFjY38Sc3-jeF_FelxkBkwAyOVfz_Yv7OwSRw=s85

This is simplest RNN which remembers its states and its past. Here Xt is the input and edge is the state/output.
We somehow need to feedback our previous steps in memory. For that we need our NN A(the green box) to remember the past.

9. Long Term Dependencies:

Let’s explain with a story.
Mary and John went to the kitchen. Mary and John are cooking breakfast and John went to the bathroom. Now question arises where does John went? In order to get this answer, I need to remember about the past that Mary went to the kitchen…
This kind of information is stored in the state for a longer time. So, we need to remember only two things: history and important information that needed. Finally long term dependencies is a problem that lies here.



