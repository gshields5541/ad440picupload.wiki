Welcome to the ad440picupload wiki!

The following project was designed to use technologies associated with Amazon Web Services (AWS) and to demo the use of server-less technology. 

The problem:

The mechanism for uploading files from a browser is not new. This has been around since the Internet has been around. In an environment of servers, it’s very easy to use Django, Express, or any popular framework "Flavor Of The Month". It’s not an exciting topic — until you experience the following:

Imagine that you have an application that uploads files. All is well until the site suddenly gains popularity. Instead of handling a gigabyte of uploads a month, the usage grows to several hundred gigabits an hour for the month leading up to tax day. But then, the usage drops back down again for another year. This is exactly the problem that has to be solved.

The solution:

1. Set up a serverless S3 uploader app for a test drive, where you can upload a JPG file and it will push the file from the browser to an S3 bucket via a use of a Lambda function. What’s happening behind the scenes is a two-step process — first, the web page calls the Lambda function to request the upload URL, and then it uploads the JPG file directly to the S3 bucket:
![](/Users/GeraldFShieldsJr/Desktop/images/Screen Shot 2019-08-05 at 2.54.00 PM.png) -> ![](/Users/GeraldFShieldsJr/Desktop/images/Screen Shot 2019-08-05 at 2.54.28 PM.png)
