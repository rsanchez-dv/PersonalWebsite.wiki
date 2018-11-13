This is a guide to setting up and explaining every component on the site.

This project is a simple way of providing additional information that can not be added to my resume.This project is NOT COMPLETE YET. What is deployed is whats currently on master.

## Todo

There are several features that I want to implement in this website such as adding [sliding components](https://github.com/mciastek/sal) you find on a landing page and providing some sort of interactivity for the viewers. Whats currently checked is from the master, other features may have been implemented on a different branch.

- [x] Set up Vue Project
- [x] Create a simple Home Page
- [x] ~~Add Sliding components on the homepage~~
- [x] Provide routing to other pages
- [x] Deploy somewhere
- [x] ~~Implement pdf.js for the resume part~~ 
- [x] Implement projects page
- [x] Refactor the content.vue to not look like a Wikipedia page.
- [x] Add in my personal information (Probably Not Public)
- [ ] Refactor CSS code, seriously I could do better
- [ ] Fix (again) mobile compatibility
- [ ] (BONUS) A back-end?

## Basic Design

The tentative design is the following:

![sitemap image](https://i.imgur.com/OIoVzkb.png)

As I work on this I might add more pages.

### Home Page

For the home page I want to give the following

* Who Am I?
* Educational background
* A brief list of projects (Routes to actual projects page)
* Experiences
* Skills
* Interests

Using the sliding components will help section everything off.

### Projects

Here i go into detail about each project that I have worked on along with images to show off the development and final product. 

### Resume

Basically a [tl;dr](https://en.wikipedia.org/wiki/TL;DR) version of the homepage with just the important stuff employers wanna see. Basically it sends you to a google drive with the pdf there. Vue-PDF has given me some trouble since I wanted the pdf to be rendered on this site however I set it aside and continued with just linking it to google drive.


## Technology

Here is  a list of technologies that was used in this project (as of right now):

**Frameworks**

* Vue.js
* Bootstrap 4

**Tools**
* Visual Studio
