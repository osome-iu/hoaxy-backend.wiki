I have been recently working to update Hoaxy backend to comply with new Twitter API version 2, below I will mention repo I worked on and the files that's been changed and Twitter endpoints and references.

# Twitter websites and documentations explains the migrate from V1 to V2:
1. This link shows the difference of JSON response between V1 and V2. https://developer.twitter.com/en/docs/twitter-api/migrate/data-formats/standard-v1-1-to-v2
2. This link shows the endpoint of the rules which are the parameters for filtering, and the filter stream endpoint. https://developer.twitter.com/en/docs/twitter-api/tweets/filtered-stream/api-reference.
3. This link shows the parameter we need to pass to get the required response, since the default JSON response gets only ID and Text any extra field needed has to pass it as a parameter. https://developer.twitter.com/en/docs/twitter-api/migrate/data-formats/activity-streams-to-v2.

# Files that has been changed:
## Note I didn't delete the old code I have commented it out and add the new code so you can see what is the difference
1. The file __init__.py, go to hoaxy-backend\hoaxy\utils. I changes the method that add the rules to the filter stream, in hoaxy case these rules are sites we filter the tweets by the url of these sites. The method name is "def get_track_keywords(site_tuples)".
2.