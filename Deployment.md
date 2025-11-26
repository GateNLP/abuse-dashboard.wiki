# Deploying the Dashboard


## Indexing Social Media Posts

Before you can deploy the dashboard you will need to produce an Elasticsearch index containing the social media posts you wish to analyse. Whilst the data obtainable from most platforms comes as JSON, which could be indexed as-is by Elasticsearch, in most cases the files will need to be modified so that they follow the specific structure assumed by the dashboard. As the dashboard was originally developed to analyse X/Twitter data which had been proicessed by the GATE Hate application, the expected format is GATE JSON.

GATE JSON stores the text of a post in the top level `text` field while almost everything else is then treated as an annotation (i.e. information associated with a text span).

```
{
    "text": "This is the text of the post",
    "entities": {
        "Tweet": {
            // metadata from the original post
        },
        "Abuse": {

        }
    },
    "tweet_kind": "original",
    "platform": "Twitter"
}
```

Note that regardless of the platform the post is from the annotation listed in the `entities` section is `Tweet` and it's content must conform to the [v1.1 X/Twitter JSON](https://developer.x.com/en/docs/x-api/v1/tweets/post-and-engage/api-reference/get-statuses-show-id)[^1].


## Configuration Files


## Building and Running the Docker Container

The dashboard has been designed to be deployed as a Docker container. We do not currently publish images but assuming you have Docker installed then you can easily build an image using the correct tags etc. via Docker Compose with the command:

```
docker compose build
```

Once the image has been built then the dashboard can be brought up using the standard compose command

```
docker compose up -d
```


[^1]: A [sample JSON file](Deployment/sample-v1.1-tweet.json) is available if the X/Twitter documentation for this format disappears.