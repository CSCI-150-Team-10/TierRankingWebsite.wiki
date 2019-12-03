# Welcome to the TierRankingWebsite wiki!
*The goal of the website is to provide a user based ranking system on various products.*
## Breakdown
 ### Frontend Content:
     HTML -  skeleton structure for the website
     CSS  -  beautify the skeleton structure
         1. Login Page
         2. Sign Up Page
         3. Dashboard Page
         4. Setting Page

 ### JAVASCRIPT Functionality of website 
        1. Manipulate HTML elements/nodes
            a. Animation
            b. Lazy loading
## Backend:
 ### NodeJS
     1. Handles request from users
          a. Read and sends data from and to database
          b. Route endpoint page base on user request
     2. Crawler - NPM package
          a. Scrape data from websites
 ### MongoDB - Database
     1. Handles CRUD (Create, Read, Update, Delete)
     2. Databases
          a. Users Table
          b. Item Table
          c. List Table
## Initial Features
     1.User Accounts
     2.Share with friends
     3.Categories
     4.Users Create Lists
     5.Voting Features
     6.URL to buy products
## Revise Features
     1.User Accounts
     2.Users Create Lists
     3.Voting Features
     4.URL to buy products
     5.Dark Mode
## Functional Requirements
     ID: FR1
     Title: User Accounts
     Desc: User will creat account.
     Rat: Users will need account to have access to feature.
     Dep: None

     ID: FR2
     Title: Create List.
     Desc: Users will create list.
     Rat: To have more content.
     Dep: FR1, FR6

     ID: FR3
     Title: Voting
     Desc: User will vote on products to rank them.
     Rat: Save and verify user
     Dep:FR1

     ID: FR4
     Title: Share with friends.
     Desc: Share list with friends.
     Rat: Need list to share.
     Dep: FR2

     ID: FR5
     Title: URL of products.
     Desc: URL used to link product if user want to buy them.
     Rat: Need list and Products to have URL.
     Dep: FR2

     ID: FR6
     Title: Categories.
     Desc: Categories of products full of lists.
     Rat: Have Lists by Product type.
     Dep: None 