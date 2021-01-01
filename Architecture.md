# Overview

## Visit the homepage

![serverless-homepage](https://user-images.githubusercontent.com/43891734/103442684-d8056f80-4c58-11eb-8424-e16ebc4698b1.jpg)

1. The user enters the URL of the homepage in his browser: https://migueli.to

2. The domain name gets resolved as an [ALIAS record](https://support.dnsimple.com/articles/differences-between-a-cname-alias-url/) pointing to a CloudFront distribution. The SSL certificate issued to migueli.to is valid as migueli.to is an **Alternative Domain Name** for the distribution and the certificate is properly bound to it.
3. The CloudFront distribution acts as a Content Delivery Network (CDN) for a static website hosted in an S3 bucket. This website consists of just the index.html that the user sees in the browser window plus a bunch of css and js files.
4. The homepage is then rendered in the browser window. The user enters a URL in the box and then hit the **Shorten link** button.
5. An asynchronous call is made against an API Gateway endpoint. This endpoint in turn triggers a Lambda function that generates a short unique code (e.g. xC8LZ18) for the URL passed as an argument.
6. This code is actually the name of a file in an S3 bucket (for simplicity the same bucket used to host the website). The file, using [a special feature of S3](https://docs.aws.amazon.com/AmazonS3/latest/dev/how-to-page-redirect.html), is created with an attribute that points to the origin URL (the file is indeed empty as its only purpose is to redirect the user back to this URL).
7. The shortened URL gets back to the user as a link.

## Follow a shortened link

![serverless-follow-link](https://user-images.githubusercontent.com/43891734/103443134-6deec980-4c5c-11eb-9f02-5474645e4fb5.jpg)

1. The user clicks on the generated short URL: https://migueli.to/xC8LZ18
2. The domain name gets resolved as an alias of a CloudFront distribution, that in turn has an S3 bucket as origin. (same)
3. The shortened URL is therefore transformed into a request for a file or object (named xC8LZ18) to an S3 bucket.
4. The S3 bucket finds the file and instead of returning its contents along with a 200 response, it returns a redirection code 3xx with a `Location` header pointing to the URL provided by the user. And this is so because of the special attribute that the file carried when it was created in the bucket.

# Amazon Web Services

## S3

Every shortened URL generated is an object within an S3 bucket. The S3 bucket is [configured to host a static website](https://docs.aws.amazon.com/AmazonS3/latest/dev/WebsiteHosting.html) so that the [homepage](https://migueli.to) can be served at /index.html.

Files are stored in the bucket making use of [the redirect page feature of S3](https://docs.aws.amazon.com/AmazonS3/latest/dev/how-to-page-redirect.html). This feature enables you to attach a special metadata named `x-amz-website-redirect-location` that points to the URL you want to be redirected to when accessing the file. That is, you won't get a `200 OK` response with the contents of the file but instead a `301 Moved Permanently` and the corresponding `Location` header with the URL you provided.

It is important to note that when using an S3 bucket as a static website then you get *another* endpoint for it. Every bucket in S3 can be accessed by means of a virtual hosted style URL like the following:

http://migueli.to.s3.eu-west-1.amazonaws.com/

But this URL (assuming you made your bucket public) will yield a XML listing of all your files when hit. For a web response you will need to use the static website URL instead:

http://migueli.to.s3-website-eu-west-1.amazonaws.com/  

### Domain name

If you want to use your own domain name with your S3 bucket instead of the virtual hosted style URL they provide then you will need to name your bucket accordingly. From the [official documentation](https://docs.aws.amazon.com/AmazonS3/latest/dev/VirtualHosting.html#VirtualHostingCustomURLs) of S3:

> Amazon S3 uses the hostname to determine the bucket name. So the CNAME and the bucket name must be the same.

In other words, when you go to your DNS provider to configure your domain name so that points to your bucket (either as an ALIAS or a CNAME record) you must make sure that both the bucket and the domain are named equal in order for Amazon to link them together.

Also don't forget that the ALIAS or CNAME record should use the static website URL and not the default one.

## CloudFront

As the [official documentation](https://docs.aws.amazon.com/AmazonS3/latest/dev/website-hosting-custom-domain-walkthrough.html) of S3 says:

> Amazon S3 does not support HTTPS access to the website. If you want to use HTTPS, you can use Amazon CloudFront to serve a static website hosted on Amazon S3.

When setting up your CloudFront distribution there are two things that you must pay attention to:

* Upon clicking on the **Origin Domain Name** input field under the Origin Settings you will be presented with a dropdown of AWS resources that are candidate origins, the first one being most likely your S3 bucket. You MUST NOT select this bucket origin but instead fill it in with the static website URL.
* The **Default Root Object** setting (under Distribution Settings) must be filled in with your homepage path, e.g. index.html.

Additionally don't forget to update your DNS records to point to your distribution **Domain Name**, e.g. d2d122jwaflsc1.cloudfront.net.

### SSL

For enabling HTTPS access with CloudFront you will first need to load your certificate into AWS. For this matter you must use the **Import a certificate** wizard from the [AWS Certificate Manager](https://docs.aws.amazon.com/acm/latest/userguide/import-certificate.html) (ACM) and provide three things:

* The SSL certificate issued by your DNS provider.
* The private key used to generate the certificate.
* The certificate chain also got back to you by your DNS provider.

Make sure to check out [the correct format required](https://docs.aws.amazon.com/acm/latest/userguide/import-certificate-prerequisites.html) for all of these documents.

Finally go to your distribution settings and fill in the **Alternate Domain Names** with your domain name and select the **Custom SSL Certificate** you just imported from the dropdown presented upon clicking the input field:

![CloudFront settings](https://user-images.githubusercontent.com/43891734/103251669-f9750b80-4979-11eb-898c-35077c75d3f6.png)

## API Gateway

When hitting the **Shorten link** button on the homepage an asynchronous call will be made against an API Gateway endpoint to retrieve the shortened URL from your Lambda function.

The only thing you need to remember is to copy this endpoint URL into the `action` attribute of the form. There are a bunch of methods you can use to obtain this URL:

* The easiest is to look for it in the `sls deploy` command output:

  ```yaml
  endpoints:
    POST - https://n4d3b0b0of.execute-api.eu-west-1.amazonaws.com/dev/
  ```

  But you may have missed it when you deployed and now you're stuck not knowing where to look. In that case there are a couple of alternative methods.

* Build it yourself by using the AWS CLI:

  ```bash
  API_ID=$(aws apigateway get-rest-apis --output text --query 'items[0].id')
  AWS_REGION=$(aws configure get region)  # in case you've got a profile activated
  AWS_REGION=$(jq -r '.region' <config.json)  # always better from a config file
  API_STAGE="dev"
  API_STAGE=$(jq -r '.stage' <config.json)
  INVOKE_URL="https://${API_ID}.execute-api.${AWS_REGION}.amazonaws.com/${API_STAGE}"
  ```

* Visit the [API Gateway page on the AWS console](https://eu-west-1.console.aws.amazon.com/apigateway/main/apis?region=eu-west-1) and look for the **Invoke URL** inside the **Stages** section of your API.

### CORS

The [API Gateway official documentation](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html) gives an excellent explanation of what CORS is and what you can do about it:

> Cross-origin resource sharing (CORS) is a browser security feature that restricts cross-origin HTTP requests that are initiated from scripts running in the browser. If your REST API's resources receive non-simple cross-origin HTTP requests, you need to enable CORS support.

Not handling CORS properly will result in the following error from your browser when hitting the **Shorten link** button and therefore communicating with your API endpoint:

![CORS error message displayed in Chrome](https://user-images.githubusercontent.com/43891734/103251724-4527b500-497a-11eb-82b0-df92cd652ca9.png)

(You'll need to enable DevTools in Google Chrome to see this message by right-clicking somewhere on the page and selecting **Inspect**)

The reason why CORS comes in to play here is because you're sending a POST request from the origin migueli.to to a resource in n4d3b0b0of.execute-api.eu-west-1.amazonaws.com and that pretty much qualifies as a *cross-origin* HTTP request.

In this case though **it won't be necessary to enable CORS at the API Gateway level** (as explained in the [docs](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html)) because the request is a simple one and therefore doesn't need preflight. The appropriate headers will then have to be handled by the Lambda function. 

## Lambda

The only relevant bit about the code itself is how CORS headers are stuffed into the response delivered by your function:

```python
def handle(event, context):
	# ...
  return {
    "statusCode": 200,
    "body": json.dumps({
      "path": "...black magic..."
    }),
    "headers": {
      "Access-Control-Allow-Origin": "*"
    }
  }
```

## Certificate Manager

To enable HTTPS access to your CloudFront distribution and therefore to your homepage as well as your generated shortened URLs, just remember to import your SSL certificate as given by your DNS provider. Use the wizard as explained above.