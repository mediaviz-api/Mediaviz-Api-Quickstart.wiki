# MediaViz API Documentation

Welcome to the MediaViz API! This guide helps you get started with photo uploads and curation using our AI platform.

---

## 📚 Table of Contents

1. [Getting Started](#getting-started)
2. [Create Account](#creating-your-account)
3. [Authentication and Access Tokens](#authenticating-and-access-tokens)
4. [Create Collection](#create-collection)
5. [Upload Photos](#uploading-photos)
6. [Check Model Run Status](#checking-on-run-status)
7. [View Analysis Results](#viewing-photo-analysis-results)

This quick-start guide will help you dive into making calls to the MediaViz API so that you can start using MediaViz AI photo curation.

Here are the big picture steps to get started on our platform: 

1. Create a new user account (and associated company).  
2. Request an access token associated with your user account, to be used for all subsequent API calls.  
3. Create a Collection.  
4. Upload photos to the Collection so that MediaViz can run AI analysis.  
5. View results to see outputs, including the curated Top Photos.

I’ll walk you through each step in detail. Let's get started!

## Creating Your Account

To start using the MediaViz API, you’ll first need to create a user account for your company. Under this account, you’ll be able to create different users for team members who may need access to your assets.

### Create the First Company User

This initial setup is accomplished by calling **Create New User and Company**.  
<code>POST /api/v1/users/new_company</code> 

Following the example, you’ll need to provide the user’s:
* Name  
* Email address  
* Password desired (note: this must follow standard password security conventions: at least one uppercase letter and one special character)
* Account type - set this to 3 for this Create New User and Company endpoint
And the company's:
* Company name

A successful response will: 

* Send an email verification. Clicking the email link will verify your account.  
* Return a unique user ID and company ID.   
  Record these numeric IDs, as you’ll need them for subsequent API calls.  
  The user ID will also be returned with each successful login (see Authenticating and Access Tokens below).

### Request Sample

#### 
```bash
curl -X 'POST' \
  'https://api.mediaviz.ai/api/v1/users/new_company' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{  
    "user": {  
        "name": "John Smith",  
        "email": "myemail@example.com",  
        "password": "myPassword1\!",  
        "account_type": 3  
    },  
    "company": {  
        "name": "my-example-biz"  
    }  
}'
```

### Response Sample

```json
{  
  "id": 8507,  
  "company_id": 8113,  
  "name": "John Smith",  
  "email": "myemail@example.com",  
  "account_type": 3,  
  "location": null,  
  "phone_number": null,  
  "birthday": null,  
  "profile_picture": null  
}
```

If you intend to instead create a new user for an existing company, the request format is similar - it will exclude the "company" piece, and instead provide an additional parameter "company_id" under the "user" section. It will also use an account_type value of 1 (standard user) or 2 (company admin) instead of 3. This request must be made by a user who has sufficient permissions to create users at the provided company; the user who originally created and thus "owns" the company in our system has those permissions. The identity of the requesting user is indicated by providing their authentication token as detailed in the below section.

## Authenticating and Access Tokens

Now that you’ve created an account, you’ll need to log in to use the MediaViz platform. 

To authenticate, call the **Get Access Token Login**.  
<code>POST /api/v1/token/</code>

Following the example, you’ll need to provide the user’s:

* Email address  
* Password

A successful log in will return an access token, a refresh token, and your unique user ID. These tokens will be valid for 24 hours.

**The refresh token is especially important, as it’s used most often for authenticating subsequent API calls.**

### Request Sample

```bash
curl -X 'POST' \  
  'https://api.mediaviz.ai/api/v1/token/' \  
  -F 'username="myemail@example.com"' \
  -F 'password="myPassword1\!"'
```

### Response Sample

```json
{  
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1KiJ8.eyJ1c2VyX2lkIjoiODUmNyIsImV4cCI6MTc0MzQ2NzY7OX1.W7HY9KKrfqLG5UUtf-vdfbKjjIMe69nE5l2AP9_ouhE",  
  "token_type": "bearer",  
  "refresh_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIPzI1NiJ8.eyJ1c2VyX2lkIjo4NTA3LCJleHAiOjE3NDYwNDE2Nzl6.EfC5Yp-6uZyFBXsnwKcgsTnAPLqrFdUyE52h9bcOyEI",  
  "user_id": 8507  
}
```

## Create Collection

Now that you’ve successfully authenticated with the API, you’re ready to start using the MediaViz platform. 

In order to upload photos, you’ll need to create a new Collection (project) to hold them.

A **Collection** on our platform refers to a container that represents a single photo collection. **Collections contain photos and belong to system users.**


## !<img width="1407" alt="Screenshot_2025-04-04_at_1 29 01_AM" src="https://github.com/user-attachments/assets/b29fc8cd-b092-4467-9a99-61afb3aacad2" />]

**Most API calls (retrieving photos, running AI models, and so on) are performed at the Collection level.** 

To start a new project, make a call to **Create Collection**.  
<code>POST /api/v1/project_outcome/</code>

The call to create a Collection takes query parameters that allow users to specify:
- Which collection-level **Outcomes** you would like for this collection
- Which additional **Models** you would like to be run for this collection

A successful response will return a unique identifier known as {project_table_name}.   
The identifier will resemble this: *z-photos-8113-e603de61-da0b-4afe-ba3d-c32658e336fd*. The first number after -photos- is your company ID. The rest of the identifier is a unique code generated by our system.

**Record the Collection identifier**. You’ll typically provide this parameter in subsequent API calls to run analysis on your photos.

### Request Sample
```bash
curl -X 'POST' \  
  'https://api.mediaviz.ai/api/v1/project_outcome/?outcomes=curation' \  
  -H 'accept: application/json' \  
  -H 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciviJIUzI1NiJ8.eyJ1c2VyX2lkIjoiODUwNyIsImV4cCI6MTc0MzQ3MjQ5MH0.vu_KHS_lM3Q6KOA61tE4pf2dtwbnhX4uyXcoQMD0_Fo' \  
  -H 'Content-Type: application/json' \  
  -d '{  
    "name": "my-wedding-project",  
    "private": false,  
    "description": "wedding photos 2026"  
}'
```

### Response Sample

```json
{  
  "private": false, 
  "description": "wedding photos 2025",  
  "id": "e603de61-da0b-4afe-ba3d-c32658e336fd",  
  "name": "my-wedding-project",  
  "project_table_name": "z-photos-8113-e603de61-da0b-4afe-ba3d-c32658e336fd",  
  "date_created": "2026-03-01T20:55:09.776417",  
  [...]
}
```

## Uploading Photos
Once you’ve created a Collection, you’re now ready to upload photos for MediaViz AI analysis. 

**Uploading photos is always done in tandem with running models.** For your collection, in order to get the request format for your photo uploads, use this endpoint:
<code>POST @router.get("/project_outcome/{project_table_name}") </code>
The response for this will be the format, including request headers and body, that you will use to send your photo. 

