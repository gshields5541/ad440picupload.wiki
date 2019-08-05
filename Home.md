Welcome to the ad440picupload wiki!

The following project was designed to use technologies associated with Amazon Web Services (AWS) and to demo the use of server-less technology. 

The problem:

The mechanism for uploading files from a browser is not new. This has been around since the Internet has been around. In an environment of servers, it’s very easy to use Django, Express, or any popular framework "Flavor Of The Month". It’s not an exciting topic — until you experience the following:

Imagine that you have an application that uploads files. All is well until the site suddenly gains popularity. Instead of handling a gigabyte of uploads a month, the usage grows to several hundred gigabits an hour for the month leading up to tax day. But then, the usage drops back down again for another year. This is exactly the problem that has to be solved.

The solution:

Set up a serverless S3 uploader app for a test drive, where you can upload a JPG file and it will push the file from the browser to an S3 bucket via a use of a Lambda function. What’s happening behind the scenes is a two-step process — first, the web page calls the Lambda function to request the upload URL, and then it uploads the JPG file directly to the S3 bucket. AWS Lambda lets you run an application without rigging or managing servers. It is an event-driven computing platform. The code is executed in Lambda upon configured event trigger (in this case AWS's Api Gateway):

1. Once a file been added, request the GetSignedURL API to have a pre-signed URL to upload file directly to S3
Process one file at a time, the Dropzone.options.url is changes over time for each file
2. Use a PUT method to simplify configuration on S3 (But use a POST method in the AWS API Gateway), so we should modify the upload behavior of Dropzone (it always uses a formData scenario)

How to setup the app:

1. Create a S3 bucket as a location to store the files. Configure the Bucket Policy An example will look like this:

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AddPerm",
            "Effect": "Allow",
            "Principal": "*",
            "Action": [
                "s3:PutObject",
                "s3:PutObjectAcl"
            ],
            "Resource": [
                "arn:aws:s3:::mypicbin/*.jpg",
                "arn:aws:s3:::mypicbin/*.png",
                "arn:aws:s3:::mypicbin/*.gif"
            ]
        },
        {
            "Sid": "AddPerm",
            "Effect": "Deny",
            "Principal": "*",
            "Action": [
                "s3:PutObject",
                "s3:PutObjectAcl"
            ],
            "NotResource": [
                "arn:aws:s3:::mypicbin/*.jpg",
                "arn:aws:s3:::mypicbin/*.png",
                "arn:aws:s3:::mypicbin/*.gif"
            ]
        }
    ]
}

Also, configure the S3 CORS policy: An example will look like this:

<?xml version="1.0" encoding="UTF-8"?>
<CORSConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
<CORSRule>
    <AllowedOrigin>*</AllowedOrigin>
    <AllowedMethod>GET</AllowedMethod>
    <MaxAgeSeconds>3000</MaxAgeSeconds>
    <AllowedHeader>Authorization</AllowedHeader>
</CORSRule>
<CORSRule>
    <AllowedOrigin>*</AllowedOrigin>
    <AllowedMethod>PUT</AllowedMethod>
    <MaxAgeSeconds>3000</MaxAgeSeconds>
    <AllowedHeader>*</AllowedHeader>
</CORSRule>
</CORSConfiguration>


2. Create a Lambda function that can sign a URL which allows PUT upload for each file to S3. Make sure to setup an execution role for the Lambda so it should have at least PutObject and PutObjectAcl permission on your S3 bucket. An example Role might looks like:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:*"
    },
    {
        "Effect": "Allow",
        "Action": [
            "s3:PutObject",
            "s3:PutObjectAcl"
        ],
        "Resource": [
            "arn:aws:s3:::<YOUR_BUCKET_NAME>/*"
        ]
    }
  ]
}


3. 