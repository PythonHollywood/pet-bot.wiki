Contains the twitter_pet_interface class, which is the bridge between the Pet instance and Twitter.
<br />

***

**check_replies()**<br />
Fetches reply data, parses into a dict for processing.

***
**tweet_user_mapping(self,user_mapping)**<br />
Loops through all tweets per user. Tweets back to users.<br />
***
**update_profile_pic()**<br />
Gets the pet's state, changes Twitter profile pic accordingly<br />
***
**main_status_tweet()**
Gets the pet's status, tweets status.
***
**write_pet_status()**
Gets pet's state, writes to init file specified in creator method.