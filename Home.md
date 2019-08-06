Welcome to the ad440picupload wiki!

The following project was designed to use technologies associated with Amazon Web Services (AWS) and to demo the use of server-less technology. 

The problem:

The mechanism for uploading files from a browser is not new. This has been around since the Internet has been around. In an environment of servers, it’s very easy to use Django, Express, or any popular framework "Flavor Of The Month". It’s not an exciting topic — until you experience the following:

Imagine that you have an application that uploads files. All is well until the site suddenly gains popularity. Instead of handling a gigabyte of uploads a month, the usage grows to several hundred gigabits an hour for the month leading up to tax day. But then, the usage drops back down again for another year. This is exactly the problem that has to be solved.

The solution:

Set up a serverless S3 uploader app for a test drive, where you can upload a JPG file and it will push the file from the browser to an S3 bucket via a use of a Lambda function. What’s happening behind the scenes is a two-step process — first, the web page calls the Lambda function to request the upload URL, and then it uploads the JPG file directly to the S3 bucket. AWS Lambda lets you run an application without rigging or managing servers. It is an event-driven computing platform. The code is executed in Lambda upon configured event trigger (in this case AWS's API Gateway). The code executes only when needed and can scale automatically to handle a few requests per day, and even support more than thousands of requests per second:

<img width="1440" alt="Screen Shot 2019-08-05 at 2 54 00 PM" src="https://user-images.githubusercontent.com/20196881/62501523-1bc42300-b7a0-11e9-9cca-1e49f8a8bb65.png"> 
<img width="1440" alt="Screen Shot 2019-08-05 at 2 54 28 PM" src="https://user-images.githubusercontent.com/20196881/62569532-909c6900-b843-11e9-8bf9-e11f19a6d505.png">


1. Once a file been added, request the GetSignedURL API to have a pre-signed URL to upload file directly to S3
Process one file at a time, the Dropzone.options.url is changes over time for each file
2. Use a PUT method to simplify configuration on S3 (But use a POST method in the AWS API Gateway), so we should modify the upload behavior of Dropzone (it always uses a formData scenario)

How to setup the app:

1. Create a S3 bucket as a location to store the files. 
2. Configure the S3 Bucket Policy. An example of this is:

<img width="552" alt="Screen Shot 2019-08-05 at 4 47 17 PM" src="https://user-images.githubusercontent.com/20196881/62501690-d3f1cb80-b7a0-11e9-9564-d1ee5968a4da.png">

3. Configure the S3 CORS policy An example of this is: 

<img width="516" alt="Screen Shot 2019-08-05 at 4 49 56 PM" src="https://user-images.githubusercontent.com/20196881/62501803-3d71da00-b7a1-11e9-9c00-44b50df70f59.png">

4. Create a Lambda function that can sign a URL which allows PUT upload for each file to S3. Make sure to setup an execution role for the Lambda so it should have at least PutObject and PutObjectAcl permission on your S3 bucket. An example of the execution role would be this:

<img width="535" alt="Screen Shot 2019-07-31 at 5 37 59 PM" src="https://user-images.githubusercontent.com/20196881/62566862-cd199600-b83e-11e9-9d79-70237696db10.png">

5. In the Lambda function copy the getSignedURL code in the index.js of the Lambda:

<img width="1222" alt="Screen Shot 2019-08-05 at 4 53 29 PM" src="https://user-images.githubusercontent.com/20196881/62501952-f0423800-b7a1-11e9-9c32-e44e3b9af2d0.png">

Be sure to setup the AWS_BUCKET_NAME environmental settings below.

<img width="1280" alt="Screen Shot 2019-08-06 at 11 32 23 AM" src="https://user-images.githubusercontent.com/20196881/62569219-37343a00-b843-11e9-9021-9704da0572ef.png">

6. Set up and deploy an API Gateway API with an OPTIONS method (to pass the preflight check) and a POST method with these CORS settings: 
   OPTIONS: Method must have a MOCK backend and the following headers: 

          Access-Control-Allow-Headers 'Content-Type,X-Amz-Date,Authorization,x-requested-with' 
          Access-Control-Allow-Methods ‘PUT,OPTIONS'
          Access-Control-Allow-Origin '*'

<img width="1001" alt="Screen Shot 2019-08-06 at 11 45 38 AM" src="https://user-images.githubusercontent.com/20196881/62567295-c0e20880-b83f-11e9-9278-4797949b6554.png">


   POST: method has a Lambda backend and the following header:
         "Access-Control-Allow-Origin": "*"

<img width="981" alt="Screen Shot 2019-08-06 at 11 48 49 AM" src="https://user-images.githubusercontent.com/20196881/62567533-3352e880-b840-11e9-8263-2787913d496e.png">