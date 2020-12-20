## Getting started with the Serverless framework

### Install

In MacOS X you can install it via Homebrew:

```bash
$ brew install serverless
$ sls --version
```

Alternatively others operating systems (namely CI servers) can install it via npm:

```bash
$ npm install -g serverless
```

### Create a project

There are two methods for creating a Serverless project. The first one is using the builtin wizard although only Node and Python runtimes are currently supported:

```bash
$ sls
Serverless: No project detected. Do you want to create a new one? (Y/n)
```

The second one uses the *create* subcommand:

```bash
$ sls create -t aws-python3 -p aws-lambda-url-shortener -n url-shortener
```

### Provide your function

Whichever the method you will end up with an example function named *hello* inside a `handler.py` file:

```bash
$ cd aws-lambda-url-shortener
$ ls
handler.py  serverless.yml
$ cat handler.py
...
def hello(event, context):
...
```

This function will become your AWS Lambda function when deployed and therefore is the single entry point that you must fill in to provide your logic.

However you can lay out your code as you like:

```bash
$ mkdir src
$ mv handler.py src/api.py
$ tree
.
├── serverless.yml
└── src
    └── api.py                          
```

Only remember to update your project description file or `serverless.yml` to reflect on those changes:

```yaml
functions:
  shorten:
    handler: src/api.handle
```

### Hook up an AWS event

This function is not triggered yet by any AWS event. For that matter we need to fill in the `events` section just under the handler:

```yaml
functions:
  shorten:
    handler: src/api.handle   
    events:
      - http:
          path: /
          method: post
```

In this case an API will be created automatically upon deployment in the [API Gateway](https://aws.amazon.com/es/api-gateway/) and hooked into our lambda function defined earlier.

### Managing Python dependencies

https://www.serverless.com/blog/serverless-python-packaging

1. Install the `serverless-python-requirements` plugin inside your project:

   ```bash
   $ sls plugin install -n serverless-python-requirements
   ```

   This will create a `package.json` file in case it does not exist yet, declaring the above as a dependency.

2. Extract your Python dependencies into a `requirements.txt` file:

   ```bash
   $ virtualenv venv
   $ source venv/bin/activate
   $ pip3 freeze >requirements.txt
   ```

3. Finally customize the plugin by choosing your preferred packaging method:

   ```yaml
   # This is included automatically by `sls plugin install...`
   plugins:
     - serverless-python-requirements
   
   custom:
     pythonRequirements:
       dockerizePip: non-linux|true|false
   ```

### Deployment

```bash
$ sls deploy -v
```

Your AWS credentials must be provided somehow for this step. The easiest is to leverage the [AWS CLI environment variables](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-envvars.html). So, assuming you have an [AWS profile configured](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html#cli-configure-quickstart-profiles) you would instruct Serverless to use it for communicating with AWS by exporting your profile name like this: 

```bash
$ export AWS_PROFILE=mperezi
```

However this previous setup is necessary for every new terminal session and thus it's easy to forget. A smarter alternative is to write that variable into a `.env` file and have Serverless grab it automatically by declaring so in the `serverless.yml` file:

```yaml
service: url-shortener
useDotenv: true
```

For CI servers where it makes no sense to have profiles you will then have to preload the environment variables `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` with your credentials.

Finally for removing all the resources attached to your service (or _undeploying_) run the following command:

```bash
$ sls remove -v
```

### Testing

Once you deploy your function you will see the API endpoint that triggers it in the summary section at the end:

```
endpoints:
  POST - https://n4d3b0b0of.execute-api.eu-west-1.amazonaws.com/dev/
```

You can then hit it with a curl command to see if it works:

```bash
$ curl -X POST https://n4d3b0b0of.execute-api.eu-west-1.amazonaws.com/dev/ \
	-d '{"url":"https://github.com/"}'
```

The Serverless CLI provides another alternative to the above that doesn't require to know the specific endpoint:

```bash
$ sls invoke -f shorten -d <payload>
# or
$ sls invoke -f shorten -p <path_to_payload>
```

Here _shorten_ refers to the function name as defined in the `serverless.yml` file.

However for the payload this time you will need to provide the whole API Gateway event. Fortunately the Serverless CLI already have you covered for this:

```bash
$ sls generate-event \
	  -t aws:apiGateway \
	  -b '{"url":"https://github.com/"}' | 
  sls invoke -f shorten
```

One key feature of the _invoke_ subcommand is that you can use it to test your function _locally_ before even been deployed:

```bash
$ sls invoke local -f shorten ...
```

This is specially helpful for debugging your JSON marshalling/unmarshalling.