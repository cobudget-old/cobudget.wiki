# Notes on cobudget architecture

As of May 26, 2017

## Frontend design

As explained by Rob, the frontend stores data in an in-memory database, [LokiJS](http://lokijs.org). The data in this database gets populated by API calls to the backend. 

## Backend/Frontend communication

All API calls that responds with data, is responding by sending one or more named sets of specific objects. The objects that can be sent in a response is:

* **Allocations.** See [AllocationSerializer](https://github.com/cobudget/cobudget-api/blob/master/app/serializers/allocation_serializer.rb).
* **Buckets.** See [BucketSerializer](https://github.com/cobudget/cobudget-api/blob/master/app/serializers/bucket_serializer.rb)
* **Comments.** See [CommentSerializer](https://github.com/cobudget/cobudget-api/blob/master/app/serializers/comment_serializer.rb)
* **Contributions.** See [ContributionSerializer](https://github.com/cobudget/cobudget-api/blob/master/app/serializers/contribution_serializer.rb)
* **Groups (usually only a single group).** See [GroupSerializer](https://github.com/cobudget/cobudget-api/blob/master/app/serializers/group_serializer.rb)
* **Memberships.** See [MembershipSerializer](https://github.com/cobudget/cobudget-api/blob/master/app/serializers/membership_serializer.rb)
* **Subscription_trackers.** See [SubscriptionTrackerSerializer](https://github.com/cobudget/cobudget-api/blob/master/app/serializers/subscription_tracker_serializer.rb)
* **Users.** See [UserSerializer](https://github.com/cobudget/cobudget-api/blob/master/app/serializers/user_serializer.rb)

All objects have ID's and links between objects is communicated through these Object ID's.

### Examples

(*Group 41 is Enspiral*)

* The **GET Group** call (`api/v1/groups/41`) responds with one `groups` object.
* The **GET Contributions** call (`api/v1/contributions?group_id=41`) responds with one `users` object, one `subscription_trackers` object and one `contributions` object.
* The **GET Buckets** call (`api/v1/buckets?group_id=41`) responds with 43 `users` objects, 43 `subscription_trackers` objects, one `groups` object and 102 `buckets` objects 
* The **GET Memberships** call (`api/v1/memberships?group_id=41`) responds with 243 `users` objects, 243 `subscription_trackers` objects, one `groups` object and 243 `memberships` objects.






 