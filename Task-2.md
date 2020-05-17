
Hello Connection, Finally I made it and I know I'm late but this task is a little bit hard for me that's why it takes some time but I learn many new things because of this is the intigration of many Technologies

Objective

1. Create container image that’s has Jenkins installed using dockerfile 

2. When we launch this image, it should automatically starts Jenkins service in the container.

3. Create a job chain of job1, job2, job3 and job4 using build pipeline plugin in Jenkins 

4. Job1: Pull the Github repo automatically when some developers push the repo to Github.

5. Job2: By looking at the code or program file, Jenkins should automatically start the respective language interpreter install image container to deploy code ( eg. If code is of PHP, then Jenkins should start the container that has PHP already installed ).

6. Job3: Test your app if it is working or not.

7. Job4 : if app is not working , then send email to developer with error messages.

8. Create One extra job job5 for monitor : If container where app is running. fails due to any reason then this job should automatically start the container again.

Solution
![](https://media-exp1.licdn.com/dms/image/C5612AQGrB_aG5G1yGA/article-inline_image-shrink_1000_1488/0?e=1595462400&v=beta&t=KOzZhBtKhZUyJTh3Rc65mHwGGlJayqSAdhl34x-vcco)
First I created Dockerfile with the help of this when the developer creates an image then it first Installs All Commands which is mention in RUN after download all the packages image created in docker images.

then when I launch a container it automatically starts CMD. this command will start Jenkins service inside the container & then start bin/bash

Main Work

![](https://media-exp1.licdn.com/dms/image/C5612AQGasRbc8DM8Zw/article-inline_image-shrink_1000_1488/0?e=1595462400&v=beta&t=rJ-hwHdmZ5nlW4okfQ8UYr38tjm2SwYOgYrmoh5IlZk)
When Developer Push The repo to Github then Jenkins JOB1 automatically downloads in a container and I use a little bit smart technology with the help of this it automatically transfer file container to localhost. with the help of SSH, the turning point start from here

![](https://media-exp1.licdn.com/dms/image/C5612AQFjGjMzqhnFdQ/article-inline_image-shrink_1000_1488/0?e=1595462400&v=beta&t=pOm0dX6I5mTbjiPQezMV3Q4m3QDlW842pxWLIej_gxw)
JOB2- By looking at the code or program file, Jenkins should automatically start the respective language container

![](https://media-exp1.licdn.com/dms/image/C5612AQEN5QNlTMv1BQ/article-inline_image-shrink_1000_1488/0?e=1595462400&v=beta&t=rRfG4b8iDLErGRwv7QhFPAVkojKwaTPJUJOedm5BZYc)
this code only running when they find PHP file in /root/projct/githubdata if .php not found then it is not run this service and stop the jobs

JOB3-Test your app if it is working or not.

![](https://media-exp1.licdn.com/dms/image/C5612AQEWHTDfREo-Pg/article-inline_image-shrink_1000_1488/0?e=1595462400&v=beta&t=HYZopHaWeo7GHkkLJk7ykJYioBIFvflPmRZKKwZfTsM)
![](https://media-exp1.licdn.com/dms/image/C5612AQHNAn2W3gIXhA/article-inline_image-shrink_1000_1488/0?e=1595462400&v=beta&t=-immULQnd_vF7srn0C0hev-rX2wGHvXw88HupdwDqfk)
This job check if the website is running then print done otherwise it triggered to another job which mention is else statement let's See in next job what else statement do

Job4 : if the app is not working, then send an email to the developer with error messages.

![](https://media-exp1.licdn.com/dms/image/C5612AQFgSMEvVYmFDQ/article-inline_image-shrink_1000_1488/0?e=1595462400&v=beta&t=7HXwmKqLg9cD26WZQtcpAwQocHP7JkVUyVpa7g4xHdM)
This Will Send Error message to Gmail if the job 3 failed otherwise won't

MAIL SCREENsHOT

![](https://media-exp1.licdn.com/dms/image/C5612AQFh1FayFrHkeQ/article-inline_image-shrink_1000_1488/0?e=1595462400&v=beta&t=C94X_-D3dZX-SShViDOqyHwny7dfWloA8ADzl9sjwF8)
job5 for monitor : If container where app is running. fails due to any reason then this job should automatically start the container again.

![](https://media-exp1.licdn.com/dms/image/C5612AQEDId4lbZuAJQ/article-inline_image-shrink_1000_1488/0?e=1595462400&v=beta&t=Dtl8skoNYvD4FDW7_ipbqTscarFYYdU0Byq16jswMZI)
It runs Job2 if the job2 status failed other it doesn't run it

Create a job chain of job1, job2, job3 and job4 using build pipeline plugin in Jenkins

![](https://media-exp1.licdn.com/dms/image/C5612AQHN0WedKJx1nw/article-inline_image-shrink_1000_1488/0?e=1595462400&v=beta&t=2tV95pUPFl5guRWn7E3Sb1quxDj3zPKZ8yzQaF99lTg)
 