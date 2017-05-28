# **Project Name:** UrbanEat -a restaurant finder!
 
### **Problem Statement:** 
An end user or a restaurant owner spends a lot of resources to find/ build a shared platform for both the end users and restaurant owners, which provides information about different restaurants in a city and allows end users to access the information, write reviews for the restaurants, and rate the restaurants. With individual websites for each restaurant makes it cumbersome for end users to compare two different restaurants based on the reviews provided by users and the ratings of the restaurants.

### **Proposed Solution:** 
The website/project is a restaurant search service which publishes crowd sourced reviews about restaurants. It provides information and reviews on restaurants given by the end users, where the restaurant does not have its own website. The service will have three different human users namely: Admin, End Users, and Restaurant Owners.

**Admin:** Admin is one of the users of the service provided in the proposed solution. The goals of Admin Users are to basically moderate the service platform. The specific goals of Admin users are:
1.	**Update/Delete a Restaurant:** An Admin has the sole right to update/delete a restaurant if the restaurant fails to follow the agreement between the service provider and the restaurant owner.

2.	**Update/Delete a User:** An Admin has the sole right to update/delete a user if the user fails to follow the agreement between the service provider and the end user and/or if the user is involved in writing false reviews and/or ratings.

3.	**Delete a Review:** An Admin has the sole right to update/delete a review if the admin has the information that the review was false.

The relations of Admin with other users are:
1.	View all users
2.	Delete user/s

Relationship of Admin with domain objects
1.	Admin can view/ delete an end user profile
2.	Admin can view/delete a review

**End User:** End User is another user of the service platform in the proposed solution. The goals of the End User are:
1.	**Search and Discover a Restaurant:** An end user can search and discover restaurants in a city.

2.	**Write Reviews for Restaurant:** An End User can write multiple reviews for multiple restaurants. She can update or delete the reviews too.

3.	**Rate a Restaurant:** An End User can rate a restaurant. 

4.	**Follow other users:** An End User can follow other Users.

Relationship with other users:
1.	End User can follow a Restaurant Owner

Relationship with domain objects:
1.	End user can search for restaurant profiles
2.	End user can write reviews
3.	End user can update/delete reviews

**Restaurant Owner:** A Restaurant Owner is the third and final type of user of the service platform. The goals of the Restaurant Owner are:
1.	Create/Edit/Delete the ‘offers of the day’ for his or her restaurant.

2.	Follow other users: A Restaurant Owner can follow other Users.

3.	Update: A Restaurant Owner can update profile of the restaurant

Relations with other users: 
1.	Restaurant Owner can follow other users.

Relationships with domain objects:
1.	Restaurant owner can view reviews
2.	Restaurant owner can view restaurants

### Domain Objects:
1.	**Restaurant Profiles:** 
    Gives information of restaurants such as Restaurant's name, address, image.

A Restaurant Profile’s relationship with other objects
•	A restaurant can have many reviews
•	A restaurant can be accessed by many user profiles

2.	**Reviews of the Restaurants**
•	Reviews can be written by many end user profiles
•	Reviews can be edited by end user profiles
•	Reviews can be deleted by admin profiles

3.	**User Profiles**
•	User Profiles can write reviews 
•	Users can update restaurant profiles




