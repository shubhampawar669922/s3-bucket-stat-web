# Deploying a Static Website on AWS S3 bucket.

## Introduction

This project demonstrates how to deploy and host a static website using Amazon S3 (Simple Storage Service). Static website hosting in S3 allows users to serve web pages directly from an S3 bucket without the need for a traditional web server. By leveraging AWS’s scalable and cost-effective infrastructure, static websites can be made highly available, durable, and globally accessible.

The main objective of this project is to understand how cloud storage can be used to host static web content, including HTML, CSS, JavaScript, and media files. This setup is ideal for personal portfolios, landing pages, or simple web applications that do not require server-side scripting.

## Requirements

1.	AWS account with access to S3 service
2.	Static website files (HTML, CSS, JS, images)
3.	Web browser for testing
4.	Basic knowledge of AWS Management Console


## Deploying steps

### step1 - Open S3 in AWS Console

Log in to your AWS Management Console and navigate to the S3 service

![st1](./images/st1.png)

### step2 - Create a New Bucket

Click Create bucket, enter a unique bucket name.

![st2](./images/st2.png)

### step3 - Give name to bucket

![st3](./images/st3.png)

![st4](./images/st4.png)

Now, here our bucket is successfully created.

![st5](./images/st5.png)

### step4 - Upload files and folders in that bucket

![st6](./images/st6.png)

Here, now firstly we have to add files separately and then folders as shown below:

![st7](./images/st7.png)

Click on Add files then,

![st8](./images/st8.png)

now select files which you want,

![st9](./images/st9.png)

now here files are added successfully

![st10](./images/st10.png)

![st11](./images/st11.png)

now time to add folder, click on Add folder button

![st12](./images/st12.png)

![st13](./images/st13.png)

select folder which you want,

![st14](./images/st14.png)

![st15](./images/st15.png)

here folder has added successfully. 

### step5 - hitting on browser

select index.html file

![st16](./images/st16.png)

copy object URL

![st17](./images/st17.png)

while hitting on URL on browser gets an error,

![st18](./images/st18.png)

go to permission and ON permission for that,

![st19](./images/st19.png)

![st20](./images/st20.png)

![st21](./images/st21.png)

now we have to change setting of object ownership, we have to enable ACL as below:

![st22](./images/st22.png)

![st23](./images/st23.png)

![st24](./images/st24.png)

### step6 - Make all files public 

click on object -> select all -> make public all

![st25](./images/st25.png)

![st26](./images/st26.png)

![st27](./images/st27.png)

Now, refresh browser page output will display

![st28](./images/st28.png)

### step7 - Now if you want to see all output page at once then

Go to properties section,

![st29](./images/st29.png)

Go in static website hosting section enable it,

![st30](./images/st30.png)

![st31](./images/st31.png)

Here we have successfully enable it, we will get one URL copy it and hit on browser.

![st32](./images/st32.png)

Here is output

![st33](./images/st33.png)