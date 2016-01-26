Post Scheduling is probably the most glaring and heavily requested missing feature in Ghost. Post scheduling is particularly tricky to implement in a way that will be reliable across the many different environments on which Ghost gets installed. The following document outlines the features we want to implement, UI changes that are needed, technical considerations and limitations and the requirements for general scheduling. 

### Contents:

- [Scheduling features](#scheduling-features)
- [Scheduling posts - Admin UI](#post-scheduling---admin-ui)
- [Scheduling posts - Data Model](#posts-scheduling---data-model)
- [Implementing scheduling](#implementing-scheduling)
    - [Requirements](#requirements)
    - [Solution Overview](#solution-overview)
    - [The Scheduler](#the-scheduler)
    - [The Cron](#the-cron)
- [Scheduling strategies](#scheduling-strategies)
- [Notes on Adapters](#notes-on-adapters)
- [Notes on Post Queueing](#notes-on-post-queueing)

## Scheduling features

#### Post Scheduling

The first iteration of post scheduling will provide the ability for users to set a post to be published at a date and time in the future. As part of adding this feature we will add a general solution for scheduling tasks in Ghost. 

#### Post Queueing

In the near future, we also want to add the concept of post queueing: the ability to queue your posts to be scheduled according to time rules like 'Every Tuesday at 3pm'. This is similar to Tumblr's post queue, or buffers tweet queueing functionality. The first iteration may have just a single post queue, moving forward we could have different queues for different channels etc.


#### Other / Apps

Other features which may depend on scheduling include sending reminders if you haven't written a post in a while, or sending out emails to subscribers. These features may be added to core or may be candidates for apps, either way, we will need to expose a generalised scheduling API to apps once they become a reality.

## Post Scheduling - Admin UI

From a user interface perspective, scheduling posts will be a very small and simple change to begin with.

In the post settings menu, there is a field for entering a date and time that you would like your post to be published. Currently, that date and time must be in the past. 

The validation preventing the setting of dates in the future will be removed. In the case that a user does choose a date and time which are in the future, this will trigger the publish entry in the save menu to change to say schedule instead.

![](https://d2mxuefqeaa7sj.cloudfront.net/s_E5268A4692D640FE99464A2A36AAAAA6B1F0F2998B84ED67786E4B8F45B09F8C_1453404668963_Screen%2BShot%2B2016-01-21%2Bat%2B19.26.47.png)![](https://d2mxuefqeaa7sj.cloudfront.net/s_E5268A4692D640FE99464A2A36AAAAA6B1F0F2998B84ED67786E4B8F45B09F8C_1453404668977_Screen%2BShot%2B2016-01-21%2Bat%2B19.27.32.png)

Just as a post is currently `published` only when the “publish now” button is pressed, the post should be `scheduled` when the “schedule post” button is pressed. 

Before that button is pressed, the post will remain a draft with a publish date that’s in the future. This will keep the save menu showing scheduling options, instead of publishing option. Hitting ‘schedule post’ will send an API call which will trigger all of the scheduling behaviour to happen.

#### Additional UI amends

There are two further amendments to the UI which we need to consider making alongside the introduction of post scheduling:

1. The current UI for entering a publish date and time is very basic, and doesn’t provide a great user experience. There is a plan to split the input two - one for date, which can use a calendar, and a second for time which can use a standard browser spinner. This is currently being tracked in https://github.com/TryGhost/Ghost/issues/5777, but will likely get it's own issue.
![](https://d2mxuefqeaa7sj.cloudfront.net/s_3D9194E25DC0C201A282D7EE8FDBF74929BECDBDECA2E8891B6D2DA92327E21F_1453805419591_Screen%2BShot%2B2016-01-26%2Bat%2B10.49.06.png)

2. The UI for entering a post date currently has issues around timezones. Ghost converts the entered dates to UTC, but never converts them back again (as there is no concept of what to convert to). Therefore for users who aren’t in UTC, posts will be published at the wrong time. Work on adding a timezone setting stalled some time ago, and will be restarted.

## Post Scheduling - Data Model

In order to schedule a post, we need to store two pieces of information: 1. the fact that it is scheduled and 2. when it is scheduled for. To do this, we’ll use two existing attributes of the post model: `status` and `published_at`. 

#### Status

Currently, posts in Ghost have two possible states: `draft` or `published`. The `published` state is the attribute which determines whether or not a post can be viewed on a blog.

For post scheduling, we want to add a new state: `scheduled`. Posts should remain in a `draft` state until they are ready to be published, when the user is ready, they will “Schedule” their post (mark it with the `scheduled` status) rather than publish it. The scheduler will then be responsible for publishing the post (mark the post with the `published` stats) at the correct time. 

As much as possible in the codebase, we’ve used `published` and `not published` as the logic for determining what state a post is in, so that we could add new states without breaking the key logic of whether or not a post should appear in the UI. However I’m reasonably certain a few important cases have been missed (post previews ?). These will need to be fixed as part of the post scheduling work.

#### Published At

Currently, the `published_at` attribute is set when a post is published. The user can change this attribute to a time of their choice, but must be in the past (or now). Validation in both the API and UI ensure that it is not possible to choose a date in the future.

For post scheduling, we want to be able to set the `published_at` attribute to a date in the future. Posts which have a `published_at` date in the future should not be allowed to be `published`, but rather should be set to `scheduled`. We will need to add additional logic to the model layer to attempt to enforce these rules, with some leeway as scheduling may not be exact.

For both of these properties, we’ll need to update the validation and ensure there are no side effects from using new values. 

As part of the addition of the `scheduled` status, we will also need to introduce new events into the Post Model:

- When a post has its `status` changed to `scheduled`, the data layer emits the `post.scheduled` event.
- When a post which already has a `status` of `scheduled` has its `published_at` attribute changed, the data layer emits the `post.rescheduled` event.
- When a post has its `status` changed from `scheduled` to something else which is neither `scheduled` nor `published`,  the data layer emits the `post.unscheduled` event.

## Implementing Scheduling 

A quick google for ‘wordpress scheduling problem’ or ‘wordpress scheduling cache’ shows just how much difficulty other self-install platforms have had with making this feature work reliably. 

There are two particularly tricky technical problems with implementing post scheduling which are the reason why we’ve avoided it for such a long time:

1. **Scheduling**

    Scheduling itself is a hard problem, it’s challenging to get a computer to do something at the right time without failing some of the time. This is made all the more challenging by the varied landscape of environments on which Ghost is installed. E.g. hosts like Heroku don’t keep your software running all the time but instead provide a separate service for scheduling. 

2. **Cache busting**

    Notoriously difficult, in order for new content to appear correctly, caches have to be informed to invalidate their old content at the right time. Different caches have different mechanisms for managing this (although most take the form of an HTTP call). Ghost’s built-in X-Cache-Invalidate header system* won’t work for scheduling because unlike in a normal publish event, there’s no response that gets sent through the cache to read headers from.

These technical challenges require use to think carefully about the structure of our scheduling implementation. Below are a rough set of requirements that need to be met for the solution to be complete.

\* Ghost’s X-Cache-Invalidate header system works by determining which requests to the API will result in the frontend needing to update and attaching an `X-Cache-Invalidate` header to the response. The value of the header is the path(s) that need invalidating with wildcards, e.g. `/*` means invalidate the entire frontend cache.

### Requirements

* **Call the Post API:** 

    As well as for cache busting purposes, as Ghost uses events internally, post scheduling **must** result in a call to the Post API/Data Model at the correct time, so that Ghost fires the correct events, and the dependent systems update correctly. Simply setting a published date and filtering the post list to not show posts with a future date is **not** a workable solution.

* **Extensible:**

    The code **must** be structured such that scheduling is done by a replaceable _adapter_, the same as Ghost's existing storage implementation. This allows the default version to be simple, but let those needing a different setup replace it. E.g. those on Heroku can drop in a replacement which passes the responsibility for scheduling to the [Heroku scheduler](https://elements.heroku.com/addons/scheduler).

* **Time formats:** 
    
    Post scheduling requires us to be able to set a very specific action (converting a post from scheduled, to published) to happen at a very specific time in the future (the published date). Other forms of scheduling, E.g. a post queue, use time rules like ‘Every Tuesday & Wednesday at 3pm’ which can be expressed in the cron time format. Therefore, in order to be a general solution our scheduling implementation **must** be able to handle both a datetime format and a cron time format.  

### Solution Overview

In order to achieve reliability and extensibility, the plan is to divide up responsibility for handling post scheduling into two clear parts: a system which handles what action should be scheduled when and how to cause the action to happen (**The Scheduler**), and a second system which is solely responsible for ensuring that actions happen at the specified time (**The Cron**, or **Cron Adapter**).

**The Scheduler** will be part of Ghost core. There may be many different types of Scheduler (post scheduler, post queue scheduler, etc). Eventually it should be possible for apps to also add schedulers. The Scheduler’s most important job will be providing a uniform way for the scheduled action to be called when the cron determines that it is time.

**The Cron** will be an _adapter_ in a similar style to the storage adapter we already have. It will be responsible for informing scheduled items when it is time for them to run i.e. its job is to keep time. The Cron may not necessarily be a traditional linux cronjob, The Cron Adapter is a wrapper such that the details of how keeping time is implemented are hidden and replaceable. A default Cron Adapter will be provided with Ghost that should work for the majority of self-installs.

### The Scheduler

The Scheduler needs to do the following things: 

1. provide a uniform way for scheduled actions to be called from The Cron
2. pass information about things which are scheduled to The Cron
3. respond to GET requests from The Cron about what actions should be scheduled

#### Scheduling API

The Cron may implemented in many different ways (e.g. using [node-cron](https://github.com/ncb000gt/node-cron), or [Heroku’s scheduler](https://elements.heroku.com/addons/scheduler)) and The Scheduler should try to not to make assumptions about how it works. Therefore, there needs to be a clear and consistent way for The Cron to call back to The Scheduler at the correct time. 

Providing a URI to call is a highly implementation independent mechanism for sending a message at the right time, and using our API means that we can provide both an HTTP and method call mechanism for pinging the endpoint, as we do with all API endpoints.

For the purposes of post scheduling, the proposed endpoint is:

`/ghost/api/v0.1/schedules/posts/:id/`

A ping to this endpoint at the correct time will provide all the information about what needs to happen next. I believe, according to the HTTP spec, that the ‘ping’ should be a PUT request. 

This endpoint can also be used in a less specific way in future, e.g. for post queueing, schedules may become first class objects in the API, and so the cron would ping `/ghost/api/v0.1/schedules/:id/`.

The endpoint should respond with valid HTTP response codes: 
- 200 should be returned if the task was executed correctly. 
- 404 should be returned if the task wasn’t found (E.g. it has already been run).
- 500 should be returned if the server encounters an error

When responding with 200, the API should add Ghost’s usual `X-Cache-Invalidate` header*, which The Cron Adapter can then use to perform its own additional cache busting.

#### Providing information

The Post Scheduler will listen for the `post.scheduled`, `post.rescheduled` and `post.unscheduled` events. These translate neatly to add, edit and delete statements which can be provided to The Cron Adapter. Whenever a post is scheduled, rescheduled, or unscheduled a message needs to be sent to The Cron telling it which URI to ping and at what time.

In addition to this, The Scheduler should provide a way for The Cron to request information about items which are scheduled - this is to allow The Cron to recover from failure. E.g. if Ghost is restarted The Cron may need to recreate all of its jobs. In this case the scheduler should respond with a list of URI and time pairs. In order to support a wide range of scheduling strategies (see [Scheduling Strategies](#scheduling-strategies)), it would be useful to provide the ability to request items which are scheduled to happen within a time range.

E.g. `GET /ghost/api/v0.1/schedules/posts/`
E.g. `GET /ghost/api/v0.1/schedules/posts/?from=datetime&to=datetime`


### The Cron

The Cron has just one job - to ensure that the URIs representing a scheduled task are pinged at the correct time. 

As The Cron will be an adapter which can be replaced, there needs to be a clear and documented set of methods that every cron adapter must implement. These will likely be specified in a Base Adapter similar to the existing storage implementation, along with any shared methods which could conceivably be used by any Cron Adapter. It would be nice to also have a way to check that any installed adapter is valid (implements all required methods) but we currently don’t have that for storage.

The required methods will comprise of functions to add, edit and delete scheduled items.

When The Cron pings a URI to tell it to run, it should also handle the response from that request. The URI should respond with a 200 status code if the task was successfully executed. Using the response can allow each Cron Adapter to implement extra behaviour, like retries or cache busting.

#### Default Cron

The Default Cron needs to work for the majority of self-installs. The proposal is to use the [node-cron](https://github.com/ncb000gt/node-cron) module, which is a wrapper around setTimeout that provides for setting up "jobs" using both datetime and cron time formats. It abstracts away some gnarly logic and provides a clean interface for creating jobs, no matter which time format we're using.

There are several strategies which could be used for scheduling (see the section on [Scheduling Strategies](#scheduling-strategies) at the end of this document) as a first iteration we could perhaps use [strategy c: on time](#strategy-c-on-time), however for best reliability and performance I believe that [strategy e:hybrid](#strategy-e-hybrid) is going to be the winner - that is running a regular job every [x time interval] which asks The Scheduler for any scheduled items which should happen in the next [x time interval] and setting up a job to handle each item (x time interval would be something like 5 minutes). The [node-cron](https://github.com/ncb000gt/node-cron) module should make this sort of setup quite simple.

In addition to accepting instructions from The Scheduler and creating jobs for those items, The Default Cron will also need to know when it is being initialised/constructed, so that the main job can be initialised.

The Default Cron should have some basic error handling. It should understand that a 404 from the API means the task had already been run, it should also handle other error responses and use them to retry the job something like 3 times, each after 5 minutes. 3 failures should result in the task being aborted. 

#### Cache busting

In this suggested model, cache busting is handled by The Cron. This breaks with the idea that The Cron’s only job is to ensure tasks happen at the correct time. However, because cache busting will be different in different systems we need to make it part of an adapter, and it fits neatly into the API response handling.

However, it may make more sense to have a separate cache busting adapter, which by default does what our current X-Cache-Invalidation* system does now, and can be overridden to do something different. Alternatively our existing X-Cache-Invalidation system could be extended to either provide headers as it does now, or to make a call with the same information to an endpoint configured in config.js. Varnish and Squid can both be configured to accept HTTP PURGE requests in that format. 

For the time being, I think it’s more important to make it possible to add additional cache busting logic to Ghost, than to be concerned with the how. Therefore doing it as part of The Cron is acceptable for now.

## Scheduling Strategies

There are several different strategies we can use for implementing a cron that ensures actions happen at the correct time. In the following explanations, [5 minutes] can be replaced with any time interval.

#### Strategy a: always late.

The cron runs a task every [5 minutes]. Each time it runs, that task looks at all the items which have been scheduled, finds any item that was scheduled to happen in the past, and pings the URI for those items to tell them to run.

Pros:

- very simple
- robust & reliable, recovers from failure quickly

Cons:

- posts are almost always published late by up to [5 minutes]
- need a way to refer to scheduled items, e.g. a call to the scheduler or some internal storage
- if lots of posts are scheduled close together, they may all get published simultaneously.

#### Strategy b: always early.

The cron task runs every [5 minutes]. Each time it runs, that task looks at all the items which have been scheduled, finds any item that was scheduled to happen in the past or up to [5 minutes] in the future, and pings the URI for those items to tell them to run.

Pros:

- quite simple
- robust & reliable, recovers from failure quickly

Cons:

- posts are almost always published up to [5 minutes] early
- need a way to refer to scheduled items, e.g. a call to the scheduler or some internal storage
- if lots of posts are scheduled close together, they may all get published simultaneously.

#### Strategy c: on time

The cron accepts messages from the scheduler telling it when something is scheduled, rescheduled or unscheduled.

Using something like node-cron the cron can create a job which happens at exactly the correct time. If a job is rescheduled or unscheduled, the job can be stopped and recreated as necessary.

Pros:

- posts are published at exactly the correct time

Cons:

- very complex
- subject to timing issues (changing the schedule at the time job should have run)
- may have performance issues with lots of items
- no built in recovery from failure

#### Strategy d: combo

Combine strategy c, with a backup always late cron as in strategy a.
The always late cron will run any calls which were missed, and could also request information from the scheduler and check all of the existing jobs are correct. 

Pros:

- posts are published at exactly the correct time
- robust & reliable, recovers from failure quickly

Cons:

- super complex
- still subject to some timing issues
- may have performance issues

#### Strategy e: hybrid

Using strategy b (always early) run a cron every [5 minutes] which looks to see if any items are scheduled to occur in the next [5 minutes] or if any have been missed. If there are matching scheduled items the cron sets up a job to happen at the correct time as in strategy c. If an item has been missed, its URI is pinged immediately.

Pros:

- posts are published at exactly the correct time
- robust & reliable, recovers from failure quickly
- should perform well with very large numbers of jobs

Cons:

- quite complex
- need a way to refer to scheduled items, e.g. a call to the scheduler or some internal storage
- need to validate against creating 

## Notes on adapters

At the moment, we have just one example of ‘adapters’ in Ghost - for storage. This spec requires the addition of at least a cron adapter, if not also a cache busting adapter. In the near future, there’s the possibility of search adapters, image manipulation adapters and maybe even changing our DB setup to use adapters. 

The mechanism for installing a storage adapter is to copy some code into `/content/storage/` with some requiring you also run `npm install` inside the folder to install the adapter’s dependencies. You also need to add configuration to `config.js` to tell Ghost to use it and provide any information the storage adapter needs.

Our apps setup is slightly more complete, whereby adding the code to the `/content/apps/` folder and then adding a matching item to the DB will trigger the dependencies to be installed for you. Adapters change fundamental parts of Ghost and as such are required at boot time as part of an initial setup, they’re foundations underneath rather than extras on the top as apps would be be.

Moving forward, the intention is to improve the implementation around adapters, such that installing them is done via a Ghost CLI, e.g. `ghost install adapters-npm-name` and that information in the adapter’s package.json will be used to move the adapter to the correct folder,  install dependencies and provide for configuring the adapter.

For the time being, the cron adapter should follow the same install/setup model as storage adapters.

## Notes on Post Queueing

The addition of post queuing functionality should not require any changes to The Cron Adapter, but it will require the implementation of a new Scheduler in Ghost core. 

The Queue Scheduler will need a way to record the Queue's time rules, and there may be multiple rules. We've already provided for `/ghost/api/v0.1/schedules/` as an endpoint in the API, so turning these into first class endpoints should be relatively straight forward.

The Queue Scheduler would need to be able to respond to requests from The Cron asking for the schedule within a time range. As the scheduled time will likely be in the format of cron time rules we will need to be able to convert these to datetimes. There are node modules available which can convert cron time rules to a set of past/prev datetime objects.