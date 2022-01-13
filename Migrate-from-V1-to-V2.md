## I have been recently working to update Hoaxy backend to comply with new Twitter API version 2, below I will mention repo I worked on and the files that's been changed and Twitter endpoints and references.

### The repo name I used to do the changes is "update-twitter-API-to-v2" you could checkout to this repo and continue the work.

## Twitter websites and documentations explains the migrate from V1 to V2:

1. This link shows the difference of JSON response between V1 and V2. https://developer.twitter.com/en/docs/twitter-api/migrate/data-formats/standard-v1-1-to-v2

2. This link shows the endpoint of the rules which are the parameters for filtering, and the filter stream endpoint. https://developer.twitter.com/en/docs/twitter-api/tweets/filtered-stream/api-reference.

3. This link shows the parameter we need to pass to get the required response, since the default JSON response gets only ID and Text any extra field needed has to pass it as a parameter. https://developer.twitter.com/en/docs/twitter-api/migrate/data-formats/activity-streams-to-v2.

# Files that has been changed:

## Note I didn't delete the old code I have commented it out and add the new code so you can see what is the difference

1. The file __init__.py, go to **hoaxy-backend\hoaxy\utils\** I changed the method that add the rules to the filter stream, in hoaxy case these rules are sites we filter the tweets by the url of these sites. The method name is "def get_track_keywords(site_tuples)".

2. The file stream.py, got to **hoaxy-backend\hoaxy\sns\twitter\** I have updated the API authentication method "The old version we had to use the API key and secret key to authenticate, with new version twitter provided a bearer token that can be passed as a header with the http call. I have added three method to manage the rules which are the parameters for filtering the tweets:
a. def get_rules(self)
b. add_rules_util(self)
c. def add_rules(self)
in the top of the stream file you will see the urls for the rules and stream as variables.
the rules JSON looks like this, find below:
{
    "data": [
        {
            "id": "1461025898786865165",
            "value": "url:quillette.com"
        },
        {
            "id": "1461025898786865166",
            "value": "url:arabnews.com"
        },
        {
            "id": "1461025898786865167",
            "value": "url:peta.org"
        },
        {
            "id": "1461025898786865168",
            "value": "url:pjmedia.com"
        },
        {
            "id": "1461025898786865169",
            "value": "url:redstate.com"
        },
        {
            "id": "1461025898786865170",
            "value": "url:summit.news"
        },
        {
            "id": "1461025898786865171",
            "value": "url:bongino.com"
        },
        {
            "id": "1461025898786865172",
            "value": "url:thenationalpulse.com"
        },
        {
            "id": "1461025898786865173",
            "value": "url:judicialwatch.org"
        },
        {
            "id": "1461025898786865174",
            "value": "url:townhall.com"
        },
        {
            "id": "1461025898786865175",
            "value": "url:greenpeace.org"
        },
        {
            "id": "1461025898786865176",
            "value": "url:washingtontimes.com"
        },
        {
            "id": "1461025898786865177",
            "value": "url:dailystar.co.uk"
        },
        {
            "id": "1461025898786865178",
            "value": "url:theconservativetreehouse.com"
        },
        {
            "id": "1461025898786865179",
            "value": "url:sputniknews.com"
        },
        {
            "id": "1461025898786865180",
            "value": "url:nationalfile.com"
        },
        {
            "id": "1461025898786865181",
            "value": "url:chinadaily.com.cn"
        },
        {
            "id": "1461025898786865182",
            "value": "url:revolver.news"
        },
        {
            "id": "1461025898786865183",
            "value": "url:djhjmedia.com"
        },
        {
            "id": "1461025898786865184",
            "value": "url:swarajyamag.com"
        },
        {
            "id": "1461025898786865185",
            "value": "url:childrenshealthdefense.org"
        },
        {
            "id": "1461025898786865186",
            "value": "url:globaltimes.cn"
        },
        {
            "id": "1461025898786865187",
            "value": "url:truepundit.com"
        },
        {
            "id": "1461025898786865188",
            "value": "url:hannity.com"
        },
        {
            "id": "1461025898786865189",
            "value": "url:breitbart.com"
        }
    ],
    "meta": {
        "sent": "2022-01-13T04:19:05.156Z",
        "result_count": 25
    }
}

I have updated the stream method to comply with the new endpoints and authentication.

3. The file cond.yaml, under the backend config I added the parameters we need in hoaxy, find below:
output_fields: 'attachments,author_id,created_at,entities,in_reply_to_user_id&expansions=author_id,referenced_tweets.id.author_id&user.fields=public_metrics,entities'
these are all the parameters we use in hoaxy that we pass with the https call of twitter.
the same file has the twitter API keys and bearer token "Twitter API keys are used to generate bearer token, that all what we need to authenticate.

4. The file parser.py, go to **hoaxy-backend\hoaxy\sns\twitter\**. This file derive the fields and parse, it calls the JSON object of the twitter since the structure of version one is completely different from the version two I have updated all the lines that has access to the JSON object to comply with V2. An exmple the old version looks like this: 
**tweet_raw_id = int(jd['id'])** when I want to get the tweet id
while in the new version the structure is different if we keep the above line it is gonna throw an error or doesn't read it 
this **tweet_raw_id = int(jd['data']['id'])** this comply with V2. Each line has such a json code has been updated.