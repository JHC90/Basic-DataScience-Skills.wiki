# Google Analytics


**Online Marketing Mix in a Nutshell**

 Website
 Search Engine Optimization (SEO)
 Search Engine Marketing / Advertising (SEM / SEA)
 Content Marketing
 Social Media Marketing
 Email Marketing
 Display and Affiliate Marketing
 Youtube Marketing
 Viral Campaign Marketing

Digital Funnel: AIDA
Awareness  Interest  Desire  Action (= Purchase)
kpis of AIDA
![](imgs/2020-06-19-09-37-45.png)

![](imgs/2020-06-19-09-34-29.png)

![](imgs/2020-06-19-09-36-12.png)


**Digital Analytics Herleitung ohne GA**
![](imgs/2020-06-19-09-39-02.png)

**Limits**
 Technical skills needed for configuration and specialized knowledge to interpret data
 Log file analyzers required access to web servers to obtain logs
 Tools needed customization (e.g. configuration file hacking or programming)
 Only static reports with no possibility to interact and for deep dives could be provided.
 Available data was dependent on the logging behavior of the respective web server


**GA**
 Google Analytics was introduced in 2006
 Service by Google (c.t. Maps, Mail …) for (mainly quantitative) analysis of websites
 It does not require access to any webserver and provides information “out of the box”
 “Anyone running a website” as target group

![](imgs/2020-06-19-09-41-20.png)


Actionable insights provided (examples):
 What kind of traffic does the site generate?
       Number of sessions, users and new users
 How do users interact with the website, how engaged they are?
        Pages per session, average time spent on site, bounce rate, clicks on certain links, videos watched etc.
 What are the most and least interesting pages?
       Landing and exit pages, most and least visited pages
 Who visits the website?
     Geo-related information, languages, browsers, devices, screen resolutions etc.
 How do users behave once they are on the site?
     Which site is causing bounces, how many pages on average users view
 When do users come to the site?
     Date and time of visits
 How users found the site
     E.g. whether they came through a search engine, social networks, links from other sites or direct type-in


## Market Share
 Market share of Google Analytics
     Very high – some 70%+ can be estimated
     The fact that Google Analytics use is
(presumably) part of the Google Search
Algorithm makes it even more attractive to
use
     It is in many cases “the” analytics tool but
also coexists with other solutions (e.g. Adobe
Analytics)

## Funktionsweise

 What happens „under the hood“ (simplified)
     In the device, the respective visitor is using to
access the site in question, a tracking code is
executed
     Data is collected and sent to Google Analytics
account
 Setting up Google Analytics
     Basically just requires some copy-paste of an
HTML code chunk into the respecitve site code
     Setup via Tracking ID
     Quite some platforms (Wordpress, Weebly) make
implementation even easier

Google Analytics Functional Components
 Collection: Website uses JavaScript (JS) to read events
 Processing: Transformation of transmitted events by Google Server
 Configuration: Application of settings and filters on delivered raw data (as basis for further
processing)
 Reporting: Query the processed data
![](imgs/2020-06-19-09-46-32.png)


### Berechtigungen / Permissions in GA

Accounts, Properties and Views
 Basis for permission management
 Account  n Properties  n Views
 Account: Highest level of the organization, can hold numerous properties
 Property: Layer, where typically stand-alone websites are reflected
 View: Within a Property, numerous views on the data can be defined


### Analytics
Dimensions and Metrics (in general)
 Remember from Business Intelligence?
 Metrics: The “objects of analysis”, i.e. the
things you would like to count or sum
 Dimensions: The variables you would like
to slice and dice the metrics by


![](imgs/2020-06-19-09-47-59.png)

Dimensions and Metrics (in Google Analytics)
 Metrics: Numeric aggregates (counts, sums) that are relevant for the website owner / digital
marketer (e.g. users, page views, sales etc.)
 Dimensions: Attributes that the describe the objects that are subject to the metrics


### Scope
Scope
 Google Analytics allows a quick and easy extraction of metrics and dimensions
 The underlying definitions (data model) allow combinations in many but not limitless ways.
 Every dimension and metric is attributed to a so-called Scope
 Scope Types
     User data
     Session data
     Hit data
     Product data (ecommerce)

![](imgs/2020-06-19-09-49-53.png)

 A user is the highest level of data collected
 Google Analytics generates and stores a Client ID for each user visiting the website.
 The Client ID is generated from the Google Analytics tracking code and stored within a cookie in
visitors’ browsers on their devices.
 The conclusion is that “users” is a synonym for cookies set and does not necessarily reflect
individual people as cookies are tied to browsers.
 Example: A person visiting a website on Chrome at work and then visiting the same website
from Safari on their Mac at home would be counted as two users, i.e one cookie from each
browser.
 Google Analytics subsequently appends all sessions with the same Client ID.

![](imgs/2020-06-19-09-50-47.png)

Users are made up of one or more sessions, sessions are made up of one or more hits, and hits
can have one or more products associated with them.

## User Journey in den Slides