---
title: "When the Data Doesn't Fit the Data Model"
summary: "Is there a better way to represent the data which is dealt by this application in the database?"
date: 2026-12-19
tags: [data model, databases]
# updated: 2026-12-19   # uncomment and change when you revise a published post
---

While working on projects where I have to maintain a legacy application, I always find myself thinking about what could have been done better in the design of the application. And most of the time it would be the way the data is persisted, in short the database. 

Is there a better way to represent the data which is dealt by this application in the database? This disconnect is called impedance mismatch.

99% of the time, the database would be a relational DB where data is stored as records in tables. There we have to normalise the data to avoid duplicate storage and it is usually done by stripping the data and splitting across different tables. So, if there is a many-to-one relationship, data which is referred to by many records would be saved as a single entry and we have to only maintain that single record. There are many reasons why relational databases are the most sought after of choice for many which I am not trying to mention here but there are a few occasions in my career where I really felt a need for another database model. 

In my last job, I maintained an application called webforms. This was being used by internal users to purchase insurance policies. a simple monolithic application with a DB2 (relational database) for data persistence. When you purchase a policy, the data of that single transaction is split and saved across customer, quote, policy, address, payment and many more tables, even though we used some columns with multi-valued xml data. This would have been a good use case for the document based model as all the details will be self-contained as a single entry in the database. There are other data which helps in calculating the premium also stored and relationalDB was ideal for it. Since it is a small monolith, it would be an overhead to have different databases for different domains, yet I always felt it would have been nicer to store the policy details as a document model.

When I worked in telecommunication, we had a big relational database for the network devices. Network devices are definitely interconnected which involves multiple many-to-many relationships and spread across multiple tables. The core routers, edge routers, switches, modem and their links, all spread across multiple tables. Whenever we have to find a connected device, the query involves complex joins. This would have been a great use case for graph based data model. 

Even though there are many factors like strict correctness, availability, scalability etc influences the choice of the database but when it is used in cases where it is not ideal, I feel it is the familiarity of SQL which favoured them.
