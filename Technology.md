# Technology

This document describes the technology that will be used in the system. Version numbers current at the time of this writing will be included, but the intent is that current versions of all software will be kept up-to-date as much as possible.

## Front-end (user interface)

The front-end will be a web application designed as a single page application (SPA). There will be common areas of the web UI that will be consistent and on every page. The _content_ area will change based on the user's selection. The technology for this includes:

* Angular 7
* TypeScript 3
* HTML 5
* CSS 3
* JavaScript (if needed)

## Back-end (business logic)

The back-end will be a server component that provides services to the front-end using JSON and done asynchronously. The components will be `controllers` with `methods` callable by the front-end. The technology for this includes:

* C# 7
* EntityFramework 6
* MVC 5
* WebAPI 2

## Database (SQL DB)

The database will be the persistent storage and retrieval component for the system. All the data will be stored in a single database. 