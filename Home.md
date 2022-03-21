This marks the beginning of a proper documentation. We will try to give a full Documentation about the back end for LAYA.

registry access token: glpat-yZ3mSC1wzdNaXENN2NPy

# TOC

- [Overview](#overview)
- [Technology in use](#technology-in-use)
- [Structure of the project](#structure-of-the-project)
  - [General Architecture](#general-architecture)
  - [Data Tables](#data-tables)
    - [Account](#account)
    - [Course](#course)
    - [Enrollment](#enrollment)
  - [Boot Sequence](#boot-sequence)
- [Known Issues](#known-issues)

# Overview

This is the back end for LAYA in its Vechta instance. The back end is used for keeping all the data concerning users and content. It connects to the front end over HTTP requests and responses.

# Technology in use

The Backend uses Loopback 3 as backbone technology. Loopback is a Node.js framework aiming to make it easy to create APIs. We use Loopback to organize the database for all data that is used in LAYA. Loopback provides an API that communicates via HTTP requests.

For database, we use SQLite as it is easy to maintain and fast. 

In order to be deployed in several target systems, we use Docker to set up a Container in Deployment. For further details, please consult the [Deployment Read-me](https://gitlab.informatik.hu-berlin.de/laya/vechta/laya-vechta-deployment/-/blob/master/README.md).

# Structure of the Project

LAYA back end is designed to be developed and maintained separately from the front end. This brings certain challenges such as workload in two repositories when introducing new concepts into the front end's logic. Yet, it makes it easier to maintain and backup the database for production. 

## General Architecture

We are using a Server-Client Structure to manage data in LAYA. The back end is used to persist changes in data, while all computation and alteration is done in front end. 

We use two data sources: A SQLite3 Database for our data tables and the host system's file system for file storage. The database is used to store user management info, account information and basic information about the courses. The file system is used to store data that needs to be included in courses.

![laya-backend-simple](uploads/410566c0191e132a1b8a587f16eb294d/laya-backend-simple.png "simple representation of LAYA's back end")

## Data Tables

As of now, we use several data tables that come with loopback. Some of them are extended by custom functions. The following list marks all data data tables currently in use (_loopback default tables are italic_):

- _ACL_: access control lists for loopback functions * 
- _AccessToken_: access tokens for logged on users * 
- [Account](#account): holds account information
- [Course](#course): holds all course information
- [Enrollment](#enrollment): holds all information about enrolled users 
- Flag: holds all flag information
- _Role_: list of all roles * 
- _RoleMapping_: maps users to their roles *

*: tables with asterisk are only used internally and are not modified by the front end 

Below, we lay out all the custom functions that are implemented for the data tables. For further detail on the methods, consult the accompanying file in _/common/models/${table-name}.js_

![Diagram of Database Relations](uploads/2ef15c3480e979e3e8d1bf4d4a25cb4b/database-tables.png)

### Account

Base Model: [User](http://apidocs.loopback.io/loopback/#user)

Custom Functions:

- existsByName (GET): returns true if a name exists in Accounts. Takes a string as argument.
- existsByEmail (GET): returns true if an email address exists in Accounts. Takes a string as argument.
- createStudent (POST): creates a new user; assign the role 'student'. Takes an object as argument.
- createAuthor (POST): creates a new user; assign the role 'author'. Takes an object as argument.
- getRole (GET): returns the role of a user as string. Takes the user id as a number as argument.
- changeLanguage (POST): changes the "lang" property of the data row, takes an object as argument.


### Course

Base Model: [Persisted Model](http://apidocs.loopback.io/loopback/#persistedmodel)

Custom functions:

- getCourseId (GET): returns the uuid of a course by querying its name (string)

### Enrollment

Base Model: [Persisted Model](http://apidocs.loopback.io/loopback/#persistedmodel)

Custom functions:

- createEnrollment (POST): create a new entry in enrollment table. Takes an object as argument.
- getAllByStudentId (GET): returns a list of courses a single user is enrolled in. Takes any type as argument (should be a number).
- getCourseEnrollments (GET): returns a list of enrollments of a course. Takes the course id as string as argument.
- getEnrollment (GET): returns true if a user is enrolled in a a course. Takes course id (string) and user id (number) as arguments wrapped in an object. This function does the same as built-in "findOne".


## Boot Sequence

The boot sequence has 5 scripts so far:

- 01-custom-routes.js: sets up custom routes
- 02-update-sqlite-schema.js: updates data tables if models have changed
- 03-enable-auth.js: enable authentication through loopback
- 04-create-admin.js: creates an admin user if it doesn't exist
- 99-test.js: creates sample courses

# Known Issues

Here, we collect known issues for the backend repository:

- console logs an error when name for new course is unique (which it should be)

# Access Tokens

- read access: LPFZ5ZsaLfr9sNeY99ge (due Dec 31st)


