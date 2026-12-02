---
hidden: true
noRobotsIndex: true
icon: book-open
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
---

# Changelog

## V26.12.02

#### What's Changed

* Added new Application standards to our Terms of Service https://caturra.app/legal/standards
* Application manage page
  * Allows for an easier way to update application information.
* Application domains can now be verified to show ownership of redirected domains.
* Applications can now add their own TOS and PP links.
* Updated our Authorise Page.
* Added PFP, Banner and Application Icon Uploads.

***

## V26.07.22a

#### What's Changed

* Fixed a bug with `has_followed` not saying false when a user doesn't follow another user (•˕ •マ.ᐟ

***

## V26.07.22

#### What's Changed

* Added `has_liked` to Post resources
* Added `has_followed` to User resources
* Added Select/Deselect All buttons for API scopes
* Added public application pages (can be made private)
* Added support for multiple redirect URI in applications
* Fixed Token resetting expire date
* Fixed <mark style={{'color':'purple'}}>Patch</mark> Profile endpoint allowing duplicate usernames

***

## V26.05.28

#### What's Changed

* Lookup user by UUID or @username
* Implemented the start of our language system

***

## V26.02.10

#### What's Changed

* Finally Updated All Frontend Pages To Match Our New Design
  * With This Some Pages Have Been Updated To Better Reflect The Dashboard (Like Our Homepage Background, This Also Seemed To Lag Less Powerful Machines >\_< Oops)
* Fixed Feed Performance
  * We Fixed Some Performance Issues With Some Of Our API Requests That Appeared In Our Last Update. Sorry About That •⩊•
* This Update Mostly Had Some Background Changes But Rest Assured We Have Been Working On Some Things For You All.

***

## V26.01.03

#### What's Changed

* Redesigned Our Dashboard
* Added Dashboard Profile
* Redesigned Oauth Page
* Implemented Settings Page

***

## V25.12.06

#### What's Changed

* Homepage, Register and Login pages have had a huge redesign
  * We are working towards updating our dashboards to follow our new design choices, check out [dev.caturra.app](https://dev.caturra.app/) as we will be testing them out over there first •⩊•
* We've updated the API endpoint URL for likes, check out [/post/like](https://docs.caturra.app/docs/api/v1/endpoints/post#like-unlike)
* We've updated the API endpoint URL for follow/unfollow, check out [/user/follow](https://docs.caturra.app/docs/api/v1/endpoints/user#follow-unfollow)
* We've updated the API endpoint for Posts to include the number of likes the post has
* We've updated the API endpoint for Users to include the number of followers and how many they are following
* We've added a new endpoint to allow you to easily access the Users posts [/user/posts](https://docs.caturra.app/docs/api/v1/endpoints/user#get-user-posts)
* We've added a new endpoint to allow you to easily access the Replies of any post [/post/replies](https://docs.caturra.app/docs/api/v1/endpoints/post#get-post-replies)
* We did an oops and now tokens really expire ฅ^.\_.^ฅ

***

## V25.10.27

#### What's Changed

* Added avatar to getUser
  * We added avatars to our getUser requests. This currently gives you a Gravatar URL - We plan on building our own avatar and banner system in the future ◕⩊◕

***

## V25.10.24

#### What's Changed

* Updated and fixed `Get` user
  * We did an oopsie and didn't follow our own documentation - we now follow it •⩊•
* Fix localhost redirects not working
  * When using localhost as your redirect URI on an application, it would redirect you back to us - we now appropriately redirect you back to your local environment instead of holding you hostage ദ്ദി（• ˕ •マ.ᐟ
* Forms retain data if there is a validation error
  * Instead of clearing the data within a form when you input the wrong password or email, we now prefill that old data - not your password tho ฅ^•ﻌ•^ฅ
* Added Nullable to URI validation
  * Sometimes you don't want a URI, so we now allow you to /ᐠ - ˕ -マ

***

## V25.10.07

Initial Release.
