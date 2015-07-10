# Objective

The purpose of this app is to provide a way for users to try different meals with the piece of mind of knowing that they are guaranteed to like what they order. It can sometimes be difficult to judge whether or not we will enjoy something, so we stay confined to our "usual" orders at our usual restaurants. This app allows its users to go splurge at that new, fancy, foreign restaurant downtown with much more confidence.

# Audience

There is no restrictive range on the users of this app; however, the app is generally targeted towards people with more disposable income. Users are more likely to be picky eaters and tend not to stray out of their comfort zone. Since users of this app are more likely to already have a comfort zone that they default to, the app must capture their attention and perform the required task very quickly; else, users will revert to their defaults and there will be no further purpose behind the app. 

The app provides a Plate screen which shows the top 5 suggestions for that day. This limits user choice and provides a short list from which users are able to select a meal. There are also map and search options to provide support for specific cravings and for those users who want a visual experience. Users will be using the app when they are unable to decide where to eat, such as when they're in the middle of the city and starving for food. Therefore, the app must be quick under pressure.

# Experience
After a long, hectic work or school week, people like to go out for the weekend. Maybe they're taking a day trip to the beach. Maybe they're just heading downtown. Maybe they just want to stay nearby and have a good time, but they're tired of going to the same bar every weekend. Whatever the case, there is an obvious need for variety. However, some people are not as open to experimentation as others, regardless of whether it's because they don't have as much disposable income or that they're simply picky eaters. Users of this app want variety, but also want to be sure that they're going to like what they're splurging on. 

This is where the app comes in: over time, it will have learned about the user and recognized patterns in the user's taste. So now, when it's late at night and a user is searching for dinner out of the hundreds of restaurants downtown, they're not overwhelmed with choice because they can choose out of the top 5 recommended places to go in the Plate screen. The app solves the problem mainly by eliminating the stress of choosing wrong out of so many possibilities; it's as if it has personally tried everything everywhere and knows exactly what to recommend.

## Inspiration/Reference/Competition Apps

-Foodspotting (KILL IT)

-Yelp

-Foursquare

-Zomato

-Robinhood (so beaut)

-Frolic

# Technical
## External Services
Foursquare: Know when someone checks into a location and out, business related stuff (contacts, hours), search function. FULL ACCESS TO MENU INFORMATION.

Neural network, either built or accessed, to learn about users.

Parsing function to find keywords in each meal if there is a description.

## Screens

Login/sign up screen

Plate: Top 5 suggestions (what can you see on your plate?), trending in your area.

Pick for me!: For when you _know_ where you want to go and you're already there but you don't know what to get because your bf took you on a date to some random new place. 

Search: Simple search

Favorites: Acts as bookmark

Me: Ability to edit account, location settings, data collected, etc.


Controlled with tab bar controller. Each tab also contains a table view. 

## View/View Controllers/Classes

## Data Models

-User

-Login

-Favorite ingredients

-Favorite food/restaurants/other places

-Location

-Search history

-Where and what they've eaten

-Bookmarked restaurants

-Diet constraints


Everything else will be accessed from Foursquare's API. Other APIs will be accessed as needed.

# MVP Milestones
## Week 3 (2 days)
-Finish Makestagram part 2 and review overall process of designing it.

-Finalize project details. 

-Create UML diagram for classes involved in project.

## Week 4
-Finish designing screens of app using Sketch (2 days)

-Review overall process of Makestagram (1 day)

-Read APIs for Foursquare and Google Places (1 day)

-Finish week 4 of Coursera’s Machine Learning course (2 days)

## Week 5
-Finish week 5 of Coursera’s Machine Learning course (2 days)

-Set up data models in Parse and connect Xcode project to backend as covered in Makestagram: Part 1 steps 1-7. (1 day)

-Set up View Controllers and Layout of the app as created in Sketch (1 day)

## Week 6
-Implement Foursquare API

## Week 7
-Implement machine learning algorithm

-Have MVP by end of week 7

## Week 8
-Begin user testing on Monday. Polish and debug according to results. Add possible features if necessary, then repeat.

Total time: 22 x 1.2 = 26.4 days of work.
# Optional features
Possible integration with Elliot's app idea for a dinner Uber reservation - once you've selected a place, it can forward it to his app to make the payment/reservation thing.