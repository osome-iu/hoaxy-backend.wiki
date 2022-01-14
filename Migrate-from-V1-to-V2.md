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

5. The file sns.py, go to **hoaxy-backend\hoaxy\commands\** updated the if condition of the load-tweet method to match the new JSON.

## Below find the differences between V2 JSON and V1 JSON, V2 fields in the below JSON are the fields we need at Hoaxy.
### This is V1 JSON:
[
    {
        "created_at": "Thu Nov 11 20:29:55 +0000 2021",
        "id": 1458894779853553667,
        "id_str": "1458894779853553667",
        "text": "RT @RaheemKassam: YouTube Hides the 'Dislike' Counter in Obvious Attempt to Shield Biden Regime. https://t.co/UBsL8DHh9J",
        "truncated": false,
        "entities": {
            "hashtags": [],
            "symbols": [],
            "user_mentions": [
                {
                    "screen_name": "RaheemKassam",
                    "name": "Raheem J. Kassam",
                    "id": 125128723,
                    "id_str": "125128723",
                    "indices": [
                        3,
                        16
                    ]
                }
            ],
            "urls": [
                {
                    "url": "https://t.co/UBsL8DHh9J",
                    "expanded_url": "https://thenationalpulse.com/news/youtube-hides-the-dislike-counter-in-obvious-attempt-to-shield-biden-regime/",
                    "display_url": "thenationalpulse.com/news/youtube-h…",
                    "indices": [
                        97,
                        120
                    ]
                }
            ]
        },
        "source": "<a href=\"https://mobile.twitter.com\" rel=\"nofollow\">Twitter Web App</a>",
        "in_reply_to_status_id": null,
        "in_reply_to_status_id_str": null,
        "in_reply_to_user_id": null,
        "in_reply_to_user_id_str": null,
        "in_reply_to_screen_name": null,
        "user": {
            "id": 1158306431763910656,
            "id_str": "1158306431763910656",
            "name": "Shava",
            "screen_name": "Shava09021022",
            "location": "",
            "description": "",
            "url": null,
            "entities": {
                "description": {
                    "urls": []
                }
            },
            "protected": false,
            "followers_count": 87,
            "friends_count": 243,
            "listed_count": 0,
            "created_at": "Mon Aug 05 09:19:08 +0000 2019",
            "favourites_count": 53278,
            "utc_offset": null,
            "time_zone": null,
            "geo_enabled": false,
            "verified": false,
            "statuses_count": 10905,
            "lang": null,
            "contributors_enabled": false,
            "is_translator": false,
            "is_translation_enabled": false,
            "profile_background_color": "F5F8FA",
            "profile_background_image_url": null,
            "profile_background_image_url_https": null,
            "profile_background_tile": false,
            "profile_image_url": "http://abs.twimg.com/sticky/default_profile_images/default_profile_normal.png",
            "profile_image_url_https": "https://abs.twimg.com/sticky/default_profile_images/default_profile_normal.png",
            "profile_link_color": "1DA1F2",
            "profile_sidebar_border_color": "C0DEED",
            "profile_sidebar_fill_color": "DDEEF6",
            "profile_text_color": "333333",
            "profile_use_background_image": true,
            "has_extended_profile": false,
            "default_profile": true,
            "default_profile_image": true,
            "following": false,
            "follow_request_sent": false,
            "notifications": false,
            "translator_type": "none",
            "withheld_in_countries": []
        },
        "geo": null,
        "coordinates": null,
        "place": null,
        "contributors": null,
        "retweeted_status": {
            "created_at": "Thu Nov 11 19:51:19 +0000 2021",
            "id": 1458885069255458817,
            "id_str": "1458885069255458817",
            "text": "YouTube Hides the 'Dislike' Counter in Obvious Attempt to Shield Biden Regime. https://t.co/UBsL8DHh9J",
            "truncated": false,
            "entities": {
                "hashtags": [],
                "symbols": [],
                "user_mentions": [],
                "urls": [
                    {
                        "url": "https://t.co/UBsL8DHh9J",
                        "expanded_url": "https://thenationalpulse.com/news/youtube-hides-the-dislike-counter-in-obvious-attempt-to-shield-biden-regime/",
                        "display_url": "thenationalpulse.com/news/youtube-h…",
                        "indices": [
                            79,
                            102
                        ]
                    }
                ]
            },
            "source": "<a href=\"https://mobile.twitter.com\" rel=\"nofollow\">Twitter Web App</a>",
            "in_reply_to_status_id": null,
            "in_reply_to_status_id_str": null,
            "in_reply_to_user_id": null,
            "in_reply_to_user_id_str": null,
            "in_reply_to_screen_name": null,
            "user": {
                "id": 125128723,
                "id_str": "125128723",
                "name": "Raheem J. Kassam",
                "screen_name": "RaheemKassam",
                "location": "United States",
                "description": "Editor-in-Chief of The National Pulse, Co-Founder of the War Room.",
                "url": "https://t.co/LpOtRDZKnK",
                "entities": {
                    "url": {
                        "urls": [
                            {
                                "url": "https://t.co/LpOtRDZKnK",
                                "expanded_url": "https://www.gettr.com/user/raheemkassam",
                                "display_url": "gettr.com/user/raheemkas…",
                                "indices": [
                                    0,
                                    23
                                ]
                            }
                        ]
                    },
                    "description": {
                        "urls": []
                    }
                },
                "protected": false,
                "followers_count": 375551,
                "friends_count": 2378,
                "listed_count": 2150,
                "created_at": "Sun Mar 21 19:58:27 +0000 2010",
                "favourites_count": 34286,
                "utc_offset": null,
                "time_zone": null,
                "geo_enabled": true,
                "verified": true,
                "statuses_count": 38434,
                "lang": null,
                "contributors_enabled": false,
                "is_translator": false,
                "is_translation_enabled": false,
                "profile_background_color": "003D61",
                "profile_background_image_url": "http://abs.twimg.com/images/themes/theme15/bg.png",
                "profile_background_image_url_https": "https://abs.twimg.com/images/themes/theme15/bg.png",
                "profile_background_tile": false,
                "profile_image_url": "http://pbs.twimg.com/profile_images/1471252408185544712/i7WfrUZP_normal.jpg",
                "profile_image_url_https": "https://pbs.twimg.com/profile_images/1471252408185544712/i7WfrUZP_normal.jpg",
                "profile_banner_url": "https://pbs.twimg.com/profile_banners/125128723/1641500124",
                "profile_link_color": "91D2FA",
                "profile_sidebar_border_color": "FFFFFF",
                "profile_sidebar_fill_color": "C0DFEC",
                "profile_text_color": "333333",
                "profile_use_background_image": false,
                "has_extended_profile": true,
                "default_profile": false,
                "default_profile_image": false,
                "following": false,
                "follow_request_sent": false,
                "notifications": false,
                "translator_type": "none",
                "withheld_in_countries": []
            },
            "geo": null,
            "coordinates": null,
            "place": null,
            "contributors": null,
            "is_quote_status": false,
            "retweet_count": 424,
            "favorite_count": 1378,
            "favorited": false,
            "retweeted": false,
            "possibly_sensitive": false,
            "lang": "en"
        },
        "is_quote_status": false,
        "retweet_count": 424,
        "favorite_count": 0,
        "favorited": false,
        "retweeted": false,
        "possibly_sensitive": false,
        "lang": "en"
    }
]

### The V2 JOSN:
{
    "data": {
        "entities": {
            "mentions": [
                {
                    "start": 3,
                    "end": 16,
                    "username": "GeorgePapa19",
                    "id": "850507814023942144"
                }
            ],
            "annotations": [
                {
                    "start": 31,
                    "end": 33,
                    "probability": 0.9844,
                    "type": "Organization",
                    "normalized_text": "CNN"
                }
            ],
            "urls": [
                {
                    "start": 113,
                    "end": 136,
                    "url": "https://t.co/wdXjqXbxSx",
                    "expanded_url": "https://trendingpolitics.com/doctor-stuns-cnn-by-delivering-bad-news-omicron-is-mostly-mild-there-are-no-red-flags-knab/?utm_source=Papa",
                    "display_url": "trendingpolitics.com/doctor-stuns-c…",
                    "images": [
                        {
                            "url": "https://pbs.twimg.com/news_img/1479063079245733889/eIaDGJcS?format=jpg&name=orig",
                            "width": 1015,
                            "height": 521
                        },
                        {
                            "url": "https://pbs.twimg.com/news_img/1479063079245733889/eIaDGJcS?format=jpg&name=150x150",
                            "width": 150,
                            "height": 150
                        }
                    ],
                    "status": 200,
                    "title": "Doctor Stuns CNN by Delivering 'Bad' News: Omicron is 'Mostly Mild,' There are 'No Red Flags'",
                    "description": "CNN invited on Dr. Salim Abdool Karim, a South African doctor, to discuss the latest medical information on the Omicron variant, which […] More",
                    "unwound_url": "https://trendingpolitics.com/doctor-stuns-cnn-by-delivering-bad-news-omicron-is-mostly-mild-there-are-no-red-flags-knab/?utm_source=Papa"
                }
            ]
        },
        "created_at": "2021-12-07T17:32:20.000Z",
        "id": "1468272175735918597",
        "text": "RT @GeorgePapa19: Doctor Stuns CNN by Delivering ‘Bad’ News: Omicron is ‘Mostly Mild,’ There are ‘No Red Flags’\n\nhttps://t.co/wdXjqXbxSx",
        "referenced_tweets": [
            {
                "type": "retweeted",
                "id": "1468270187535241220"
            }
        ],
        "author_id": "1423046188844998658"
    },
    "includes": {
        "users": [
            {
                "name": "Tw1tt3rSux",
                "public_metrics": {
                    "followers_count": 760,
                    "following_count": 1161,
                    "tweet_count": 14714,
                    "listed_count": 0
                },
                "id": "1423046188844998658",
                "username": "Tw1tt3rSuxx"
            },
            {
                "name": "George Papadopoulos",
                "public_metrics": {
                    "followers_count": 817624,
                    "following_count": 12080,
                    "tweet_count": 10928,
                    "listed_count": 1673
                },
                "id": "850507814023942144",
                "entities": {
                    "url": {
                        "urls": [
                            {
                                "start": 0,
                                "end": 23,
                                "url": "https://t.co/0kYQh6QnHI",
                                "expanded_url": "https://www.amazon.com/Deep-State-Target-Crosshairs-President/dp/1635764939/ref=nodl_",
                                "display_url": "amazon.com/Deep-State-Tar…"
                            }
                        ]
                    }
                },
                "username": "GeorgePapa19"
            }
        ],
        "tweets": [
            {
                "entities": {
                    "annotations": [
                        {
                            "start": 13,
                            "end": 15,
                            "probability": 0.9834,
                            "type": "Organization",
                            "normalized_text": "CNN"
                        }
                    ],
                    "urls": [
                        {
                            "start": 95,
                            "end": 118,
                            "url": "https://t.co/wdXjqXbxSx",
                            "expanded_url": "https://trendingpolitics.com/doctor-stuns-cnn-by-delivering-bad-news-omicron-is-mostly-mild-there-are-no-red-flags-knab/?utm_source=Papa",
                            "display_url": "trendingpolitics.com/doctor-stuns-c…",
                            "images": [
                                {
                                    "url": "https://pbs.twimg.com/news_img/1479063079245733889/eIaDGJcS?format=jpg&name=orig",
                                    "width": 1015,
                                    "height": 521
                                },
                                {
                                    "url": "https://pbs.twimg.com/news_img/1479063079245733889/eIaDGJcS?format=jpg&name=150x150",
                                    "width": 150,
                                    "height": 150
                                }
                            ],
                            "status": 200,
                            "title": "Doctor Stuns CNN by Delivering 'Bad' News: Omicron is 'Mostly Mild,' There are 'No Red Flags'",
                            "description": "CNN invited on Dr. Salim Abdool Karim, a South African doctor, to discuss the latest medical information on the Omicron variant, which […] More",
                            "unwound_url": "https://trendingpolitics.com/doctor-stuns-cnn-by-delivering-bad-news-omicron-is-mostly-mild-there-are-no-red-flags-knab/?utm_source=Papa"
                        }
                    ]
                },
                "created_at": "2021-12-07T17:24:26.000Z",
                "id": "1468270187535241220",
                "text": "Doctor Stuns CNN by Delivering ‘Bad’ News: Omicron is ‘Mostly Mild,’ There are ‘No Red Flags’\n\nhttps://t.co/wdXjqXbxSx",
                "author_id": "850507814023942144"
            }
        ]
    }
}

I used postman to test the endpoint urls of twitter API version one and two.

`the tech use in hoaxy backend:`
`-rw-r--r--  1 raalazza raalazza  44764205 Jul  2  2020 pylucene-7.7.1-src.tar.gz`
`-rw-r--r--  1 raalazza raalazza   2727761 Jul  3  2020 apache-ivy-2.5.0-bin.tar.gz`
`drwxr-xr-x  8 raalazza raalazza      4096 Jun  9  2021 jdk1.8.0_301`
`drwxr-xr-x  6 raalazza raalazza      4096 Jul 10  2021 apache-ant-1.10.11`
`-rw-r--r--  1 raalazza raalazza   6923559 Jul 13  2021 apache-ant-1.10.11-bin.tar.gz`
`-rwxrwxrwx  1 raalazza raalazza 570853747 Oct 13 12:17 Anaconda3-2021.05-Linux-x86_64.sh`
`-rwxr-xr-x  1 raalazza raalazza 145520298 Oct 13 12:37 jdk-8u301-linux-x64.tar.gz`
`drwxr-xr-x  4 raalazza raalazza      4096 Oct 13 13:03 apache-ivy-2.5.0`
`drwxr-xr-x 12 raalazza raalazza      4096 Oct 13 13:24 pylucene-7.7.1`


NPM version of the subsystem is 8.0.0
Node js version of the subsystem is v16.11.1