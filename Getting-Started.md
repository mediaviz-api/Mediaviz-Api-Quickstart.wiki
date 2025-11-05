
# MediaViz API Documentation

Welcome to the MediaViz API! This guide helps you get started with photo uploads, AI analysis, and curation using our powerful platform.

---

## 📚 Table of Contents

1. [Getting Started](#getting-started)
2. [Prerequisites](#prerequisites)
3. [Create Account](#creating-your-account)
4. [Authentication and Access Tokens](#authenticating-and-access-tokens)
5. [Create Collection](#create-collection)
6. [Upload Photos and Run Models](#uploading-photos-and-running-models)
7. [Check Model Run Status](#checking-on-run-status)
8. [Similarity and Curation](#curating-for-top-photos)
9. [View Analysis Results](#viewing-photo-analysis-results)
10. [Summary](#summary)
11. [What’s Next](#whats-next)

---

This quick-start guide will help you dive into making calls to the MediaViz API so that you can start using MediaViz AI photo curation.

Here are the big picture steps to get started on our platform: 

1. Create a new user account (and associated company).  
2. Request an access token associated with your user account, to be used for all subsequent API calls.  
3. Create a Collection.  
4. Upload photos to the Collection and run AI analysis.  
5. View results to see the curated Top Photos.

I’ll walk you through each step in detail. Let's get started!

## Prerequisites

You’ll be using cURL to make API calls. You can install it using your system’s package manager or by downloading it from the [official site](https://curl.se/download.html). Any utility that can make API calls with attached headers and body can be used here.

To upload photos, you’ll be using the MediaViz API Photo Uploader on GitHub. Our Uploader requires [git](https://git-scm.com/) and [Python](https://www.python.org/downloads/) to function. These dependencies can be installed via your system’s package manager or by downloading them from their official sites.

## Creating Your Account

To start using the MediaViz API, you’ll first need to create a user account for your company. Under this account, you’ll be able to create different users for team members who may need access to your assets.

### Create the First Company User

This initial setup is accomplished by calling **Create New User and Company**.  
<code>POST /api/v1/users/new_company</code> 

Following the example, you’ll need to provide the user’s:

* Name  
* Email address  
* Password desired  
* Company name
* Account type - set this to 3 for this Create New User and Company endpoint

**Notes on password creation:**

* The password must contain at least one uppercase letter and one special character.   
* The company name may only contain letters, numbers, spaces, and certain special characters (!-_@#$%^&*+=')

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
<code>POST /api/v1/projects/</code>

Following our example, you’ll need to provide: 

* Your user’s refresh token in the Authorization field  
* A name for the Collection  
* A description for the Collection

A successful response will return a unique identifier known as {project_table_name}.   
The identifier will resemble this: *z-photos-8113-e603de61-da0b-4afe-ba3d-c32658e336fd*. The first number after -photos- is your company ID. The rest of the identifier is a unique code generated by our system.

**Record the Collection identifier**. You’ll typically provide this parameter in subsequent API calls to run analysis on your photos.

### Request Sample
```bash
curl -X 'POST' \  
  'https://api.mediaviz.ai/api/v1/projects/' \  
  -H 'accept: application/json' \  
  -H 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciviJIUzI1NiJ8.eyJ1c2VyX2lkIjoiODUwNyIsImV4cCI6MTc0MzQ3MjQ5MH0.vu_KHS_lM3Q6KOA61tE4pf2dtwbnhX4uyXcoQMD0_Fo' \  
  -H 'Content-Type: application/json' \  
  -d '{  
    "name": "my-wedding-project",  
    "photo_upload_vector": 3,  
    "private": false,  
    "description": "wedding photos 2025"  
}'
```

### Response Sample

```json
{  
  "private": false,  
  "type": null,  
  "description": "wedding photos 2025",  
  "thumbnail": null,  
  "directory": null,  
  "id": "e603de61-da0b-4afe-ba3d-c32658e336fd",  
  "name": "my-wedding-project",  
  "project_table_name": "z-photos-8113-e603de61-da0b-4afe-ba3d-c32658e336fd",  
  "date_created": "2025-03-31T20:55:09.776417",  
  "photo_upload_vector": 3,  
  "number_of_photos": null,  
  "date_photos_uploaded": null  
}
```

## Uploading Photos and Running Models

Once you’ve created a Collection, you’re now ready to upload photos for MediaViz AI analysis. 

When uploading photos, you’ll be required to indicate which AI models should be run on the Collection. Models are compute-intensive algorithms that automatically analyze and assign qualities to your photos.

**Uploading photos is always done in tandem with running models.** 

To carry out the example below, you will need to: 

* Download the MediaViz API Photo Uploader from GitHub.  
* Create a text file indicating which photos to upload and which models you want to run.  
* Launch our Photo Uploader to initiate the process. 

We’ll go through each step in detail next.

### System Environment Prerequisites

To upload photos and access our AI models, you will need to pull a MediaViz project from GitHub. 

To do so, your system will need to have these programs installed: 

* **git**: used to clone our GitHub repository. Install *git* using your system’s package manager.   
* **Python**: there’s a good chance you already have Python on your system. If not, install it using your system’s package manager.

### Steps to Upload Photos

Okay, now we’re ready to upload photos and analyze them with MediaViz AI\!

**1\. Download the MediaViz API Photo Uploader.**

Download our repository from GitHub:  
git clone [https://github.com/mediaviz-api/Mediaviz-Api-Quickstart](https://github.com/mediaviz-api/Mediaviz-Api-Quickstart)

**2\. Select Photos**

Copy the folder containing photos to upload into the newly downloaded directory:  
<code>cp testpics/ \~/MediaViz-API-Photo-Uploader</code>

Or, you can accomplish this using a graphical file explorer by dragging your folder inside.

**The easiest way to follow this example is for photo files to be in .jpg format.**

**3\. Install dependencies.**

Enter the directory:   
<code>cd MediaViz-API-Quickstart</code>

Start a Python virtual environment:  
<code>python -m venv venv </code>
<code>source venv/bin/activate</code>

Install requirements:   
<code>pip install -r requirements.txt</code>

**These instructions assume you’re using Python 3\.**  
Alternatively, if you’re still on Python 2, please visit [our GitHub](https://github.com/imaige/MediaViz-API-Quickstart) to get a setup script for Python 2\.

**4\. Create a file containing your upload details.** 

Create an environment file using your preferred text editor:   
<code>nano .env</code>

And paste the following lines: 

```bash
MEDIAVIZ_PHOTO_UPLOAD_URL=[upload_URL]  
MEDIAVIZ_BUCKET_NAME=[project_table_name]  
MEDIAVIZ_API_REFRESH_TOKEN=[refresh_token]  
MEDIAVIZ_USER_ID=[user_id]  
MEDIAVIZ_COMPANY_ID=[company_id]  
FOLDER_NAME=[your_folder_name]
```

Replace the variables in brackets [ ] with your details, as outlined in the table below:

| Placeholder           | Description                                                                                                          |
|-----------------------|----------------------------------------------------------------------------------------------------------------------|
| `[upload_URL]`        | `https://4pm7gjrfnc.execute-api.us-east-2.amazonaws.com/v1/upload`                                                   |
| `[project_table_name]`| The unique Collection identifier. This identifier was returned by the API when you created a collection earlier. (e.g., *z-photos-8113-e603de61-da0b-4afe-ba3d-c32658e336fd*) |
| `[refresh_token]`     | Your user’s authentication token.                                                                                    |
| `[user_id]`           | Your user’s unique identifier.                                                                                       |
| `[company_id]`        | Your associated company’s unique identifier. This can be found in the project_table_name, as noted above.                                                                        |
| `[your_folder_name]`  | The relative path to the folder containing your photos.                                                              |


Here’s an example of an **.env file** used to upload photos: 

```bash
MEDIAVIZ_PHOTO_UPLOAD_URL=https://4pm7gjrfnc.execute-api.us-east-2.amazonaws.com/v1/upload  
MEDIAVIZ_BUCKET_NAME=z-photos-8113-e603de61-da0b-4afe-ba3d-c32658e336fd  
MEDIAVIZ_API_REFRESH_TOKEN=eyJ0eXAiOiJKV1QiLCJhbGciOiJIPzI1NiJ8.eyJ1c2VyX2lkIjo4NTA3LCJleHAiOjE3NDYwNDE2Nzl6.EfC5Yp-5uZyFBXsnwKcgsvnAPLqrFdUyE52h9bcOgEI  
MEDIAVIZ_USER_ID=8507  
MEDIAVIZ_COMPANY_ID=8113  
FOLDER_NAME=testpics
```

<!---[][<img width="856" alt="Screenshot_2025-04-04_at_12 13 53_AM" src="https://github.com/user-attachments/assets/c446030d-0d36-4895-8d38-02010c9e3540" /> --->

**5\. Select which AI model(s) to run on your uploaded photos.** 

For demo accounts, the default selection is to run all prerequisite models.   
So there’s nothing you need to do here, and you can continue to the next step. 

**6\. Run the MediaViz API Photo Uploader**

Now you’re all set for launch. 

This command will start the upload and run initial analysis on your photos:  
<code>python main.py</code>

<img width="857" alt="Screenshot_2025-04-04_at_12 13 25_AM" src="https://github.com/user-attachments/assets/876b2151-cd4c-4e7d-bd9e-06135c9201b3" />

You should see an output message—“Upload successful”—for each photo in the folder you’ve provided.

 

## Checking on Run Status

Once the upload is complete, MediaViz AI will need time to run its advanced analysis, which is a system-intensive process.

To check on the progress of a model run, call **Get Photo Upload Status**.  
<code>GET /api/v1/photos_project/{table_name}/upload_status/{model_name})</code>

   
Following our example request, you’ll need to: 

* Provide your refresh token in the authorization field.  
* Replace a portion of the URL with your Collection’s unique identifier.  
* Replace a portion of the URL with the model run you’d like to check.   
* Possible values for the *{model_name}* include: image_comparison_model, blur_model, colors_model, face_recognition_model, feature_extraction_model, image_classification_model, similarity_model, evidence_model.  
  The first six models refer to the initial upload; the latter two will be used in the next section.  
* If you choose to run multiple models on your Collection, they will complete at different times and should be checked individually as needed. Note that in nearly all cases, image_classification_model will be the last of the six prerequisite models to complete.

Following a successful request, a decimal number will be returned representing the percentage completion for the specified run. (For instance, a return value of ‘0.79’ indicates 79% completion, while ‘1’ indicates 100% completion.)

### Request Sample
```bash
curl -X 'GET' \
  'https://api.mediaviz.ai/api/v1/photos_project/z-photos-8113-e603de61-da0b-4afe-ba3d-c32658e336fd/upload_status/image_classification_model' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoiODUwNyIsImV4cCI6MTc0MzYzMDMyOX0.RwJF-KLLr8K5JgEtIeFiKWELcv-FDLNzMPHJ2St_wAo'
```

### Response Sample

0.79

##### 

## Curating for Top Photos

The initial settings used for the model run above analyzes the photos you’ve uploaded and is useful to get information on the photos’ key qualities. 

After that, you might decide that you want to curate your Collection to determine which are the best photos of the bunch.

**MediaViz AI can automatically perform photo curation for you, saving you time and human resources.**

To accomplish this goal, you will run two calls in this order: 1\) Request Similarity and 2\) Request Evidence. 

The first step will run [similarity detection](#) to weed out photos that are duplicates or are too similar. This process is needed for the second step, automated curation, when each photo will be assigned an [evidence score](#).

### Detect Similarity Between Photos

First, let’s identify photos from our Collection that are near duplicates. 

Before similarity detection - or any full-collection summary models - can be run, we must first create a Run. To do this, call **Create Project Run**.
<code>POST /api/v1/runs/</code>

The Create Project Run request must include the full list of preliminary models that were run and summary models that are to be requested, as well as the level (low/medium/high) to be requested for Similarity.

If you would like to request Evidence (photo curation), **inclusion of the "evidence_model" selector string in the Run creation will ensure that Similarity Model will automatically trigger this process once it successfully completes**.

The model name strings listed below must be provided exactly as in the below example without typos for the Run to register their presence.

### Request Sample
```bash
curl -X 'POST' \  
  'https://api.mediaviz.ai/api/v1/runs/' \  
  -H 'accept: application/json' \  
  -H 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciviJIUzI1NiJ8.eyJ1c2VyX2lkIjoiODUwNyIsImV4cCI6MTc0MzQ3MjQ5MH0.vu_KHS_lM3Q6KOA61tE4pf2dtwbnhX4uyXcoQMD0_Fo' \  
  -H 'Content-Type: application/json' \  
  -d '{  
  "project_id": "e603de61-da0b-4afe-ba3d-c32658e336fd",
  "models": [
      "blur_model",
      "colors_model",
      "face_recognition_model",
      "feature_extraction_model",
      "image_classification_model",
      "similarity_model",
      "evidence_model"
  ],
  "similarity_level": "medium"
}'
```

### Response Sample

```json
{  
  "project_id": "e603de61-da0b-4afe-ba3d-c32658e336fd",
  "project_run_index": 1,
  "models": [
      "blur_model",
      "colors_model",
      "face_recognition_model",
      "feature_extraction_model",
      "image_classification_model",
      "similarity_model",
      "evidence_model"
  ],
  "active": true,
  "name": null,
  "similarity_level": "medium",
  "normalize": true,
  "id": 40301,
  "run_date": "2025-10-27T14:43:14.760802Z"
}
```

To run a similarity detection, once a Run has been created, call **Request Collection Similarity**.   
<code>GET /api/v1/projects_similarity_queue/{project_table_name}/level/{level}</code>  
   
To modify our example request, you’ll need to: 

* Provide your refresh token in the Authorization field.  
* Replace a portion of the URL with your Collection’s unique identifier.  
* Replace the final part of the URL with one of these values: low, medium, high.

The low/medium/high value refers to how similar the photos in the collection are. We suggest using medium in most cases and high for professional photo albums where there are many near-exact duplicates expected (e.g. portraits).

After a successful response, a [Similarity Detection](#) model run will begin. As with other AI model runs, analysis is a compute-intensive process that will need time to complete. 


### Request Sample
```bash
curl -X 'GET' \
  'https://api.mediaviz.ai/api/v1/projects_similarity_queue/z-photos-8113-e603de61-da0b-4afe-ba3d-c32658e336fd/level/low' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoiODUwNyIsImV4cCI6MTc0MzYzMDMyOX0.RwJF-KLLr8K5JgEtIeFiKWELcv-FDLNzMPHJ2St_wAo'
```

### Response Sample

```json
{  
  "ok": true  
}
```

You can check on the progress by using the Status call example given in the [Checking on Run Status](#) section above—except this time, pass ‘similarity_model’ as the parameter.

### Assign Evidence Scores to Photos

>**Note**: You may only initiate a Request Evidence model run after the Similarity Detection model run is complete (see previous section). [View the run status](#), and check if the response == 1.

>**Note 2**: If you successfully created a Run above that includes "evidence_model", the Similarity Model will automatically trigger curation using the Evidence Model. As such, you can skip this section.

Next, let’s use MediaViz AI to curate the [Top Photos](#) from our Collection. 

To assign each photo an evidence score, call **Request Collection Evidence**.   
<code>GET /api/v1/projects_evidence_queue/{project_table_name}</code>

To modify our example request, you’ll need to: 

* Provide your refresh token in the authorization field.  
* Replace a portion of the URL with your Collection’s unique identifier.  
* Replace the final part of the URL with one of these values: low, medium, high. 

After a successful response, analysis will initiate. Like other model runs, analysis is compute-intensive and needs time to complete.

You can check on its progress by using the example given in the [Checking on Run Status](#) section above—except this time, passing ‘evidence_model’ as the parameter.

 

### Request Sample
```bash
curl -X 'GET' \
  'https://api.mediaviz.ai/api/v1/projects_evidence_queue/z-photos-8113-e603de61-da0b-4afe-ba3d-c32658e336fd' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoiODUwNyIsImV4cCI6MTc0MzYzMDMyOX0.RwJF-KLLr8K5JgEtIeFiKWELcv-FDLNzMPHJ2St_wAo'
```

### Response Sample
```json
{  
  "ok": true  
}
```

## Viewing Photo Analysis Results

Finally, now that your uploaded photos have been analyzed by MediaViz AI, it’s time to see the results\!

For all collections, the list of photos in a collection can be found by calling **Get Photos from Collection**. <code>GET /api/v1/photos/{table_name}/sort/asc</code>.

This request returns all Photo IDs in a Collection. The IDs can be sorted in this request by passing either 'asc' or 'desc'.

### Request Sample
```bash
curl -X 'GET' \
  'https://api.mediaviz.ai/api/v1/photos/z-photos-8113-e603de61-da0b-4afe-ba3d-c32658e336fd/sort/asc' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoiODUwNyIsImV4cCI6MTc0MzYzMDMyOX0.RwJF-KLLr8K5JgEtIeFiKWELcv-FDLNzMPHJ2St_wAo'
```

### Response Sample
```json
  [  
    [  
      1035599  
    ],  
    [  
      1035601  
    ],  
    [  
      1035602  
    ],  
    [  
      1035604  
    ],  
    [  
      1035605  
    ],  
    [  
      1035606  
    ],  
    [  
      1035609  
    ],  
    [...]
    [  
      1035699  
    ]  
  ]  
```


If we ran the Curating model to get the [Top Photos](#) in our Collection, we can also see which photos have been automatically curated by MediaViz AI.

To retrieve the curation results, call **Get Top Photos from Collection**.  
<code>GET /api/v1/photos_top/{table_name}</code>
   
To modify our example, you will need to: 

* Provide your refresh token in the authorization field.  
* Replace the end portion of the URL with your Collection’s unique identifier.

A successful request will return a list of Best 15%, Middle 70%, and Worst 15% photos. Our patented system assigns an evidence score to each photo; this call returns the photos sorted by evidence score, from the most meaningful to least.

### Request Sample
```bash
curl -X 'GET' \
  'https://api.mediaviz.ai/api/v1/photos_top/z-photos-8113-e603de61-da0b-4afe-ba3d-c32658e336fd' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoiODUwNyIsImV4cCI6MTc0MzYzMDMyOX0.RwJF-KLLr8K5JgEtIeFiKWELcv-FDLNzMPHJ2St_wAo'
```

### Response Sample
```json
{  
  "best": [  
    [  
      1035654  
    ],  
    [  
      1035668  
    ],  
    [  
      1035665  
    ],  
    [  
      1035661  
    ],  
    [  
      1035653  
    ],  
    [  
      1035677  
    ],  
    [  
      1035610  
    ],  
    [  
      1035686  
    ],  
    [  
      1035663  
    ],  
    [  
      1035599  
    ]  
  ],  
  "middle": [  
    [  
      1035699  
    ],  
    [  
      1035692  
    ],  
    [  
      1035676  
    ],  
    [  
      1035678  
    ],  
    [  
      1035606  
    ],  
    [  
      1035618  
    ],  
    [  
      1035675  
    ],  
    [  
      1035642  
    ],  
    [  
      1035645  
    ],  
    [  
      1035634  
    ],  
    [  
      1035625  
    ],  
    [  
      1035683  
    ],  
    [  
      1035666  
    ],  
    [  
      1035688  
    ],  
    [  
      1035639  
    ],  
    [  
      1035693  
    ],  
    [  
      1035640  
    ],  
    [  
      1035621  
    ],  
    [  
      1035696  
    ],  
    [  
      1035627  
    ],  
    [  
      1035698  
    ],  
    [  
      1035682  
    ],  
    [  
      1035647  
    ],  
    [  
      1035602  
    ],  
    [  
      1035631  
    ],  
    [  
      1035685  
    ],  
    [  
      1035691  
    ],  
    [  
      1035617  
    ],  
    [  
      1035672  
    ],  
    [  
      1035667  
    ],  
    [  
      1035620  
    ],  
    [  
      1035609  
    ],  
    [  
      1035656  
    ],  
    [  
      1035601  
    ],  
    [  
      1035674  
    ],  
    [  
      1035635  
    ],  
    [  
      1035643  
    ],  
    [  
      1035633  
    ],  
    [  
      1035614  
    ],  
    [  
      1035604  
    ],  
    [  
      1035669  
    ],  
    [  
      1035679  
    ],  
    [  
      1035660  
    ],  
    [  
      1035671  
    ],  
    [  
      1035649  
    ],  
    [  
      1035628  
    ]  
  ],  
  "worst": [  
    [  
      1035673  
    ],  
    [  
      1035681  
    ],  
    [  
      1035623  
    ],  
    [  
      1035632  
    ],  
    [  
      1035650  
    ],  
    [  
      1035658  
    ],  
    [  
      1035636  
    ],  
    [  
      1035605  
    ],  
    [  
      1035638  
    ],  
    [  
      1035619  
    ]  
  ]  
}
```

## Viewing Individual Photo Analysis Results

To view results for a specific uploaded photo - for example, the one whose photo ID curated as Best - call **Get Photo from Collection**.  
<code>GET /api/v1/photos/{table_name}/{photo_id}</code>

To follow our example, you’ll need to: 

* Provide your refresh token in the authorization field.  
* Replace a portion of the URL with your Collection’s unique identifier.  
* Replace the end of the URL with the specified Photo’s unique ID.

A successful request will return the photo’s uploaded filename, its original metadata, and its qualities as analyzed by MediaViz AI. These include output from all prerequisite models, similar photo sets for the provided photo, and the photo’s evidence score—results from the models run on the Collection in the examples above.

### Request Sample
```bash
curl -X 'GET' \
  'https://api.mediaviz.ai/api/v1/photos/z-photos-8113-e603de61-da0b-4afe-ba3d-c32658e336fd/1035654' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoiODUwNyIsImV4cCI6MTc0MzYzMDMyOX0.RwJF-KLLr8K5JgEtIeFiKWELcv-FDLNzMPHJ2St_wAo'
```

### Response Sample
```json
{  
  "photo_s3_link": "https://z-photos-8113-e603de61-da0b-4afe-ba3d-c32658e336fd.s3.us-east-2.amazonaws.com/uploads/DSC02345.jpg",  
  "client_side_id": null,  
  "moment_id": null,  
  "file_path": "uploads/DSC02345.jpg",  
  "image_metadata": null,  
  "tags": null,  
  "title": "DSC02345.jpg",  
  "description": null,  
  "format": null,  
  "size": "1080x1920",  
  "source_resolution_x": 300,  
  "source_resolution_y": 300,  
  "date_taken": "2023-08-06T12:58:33",  
  "date_modified": null,  
  "date_guessed": null,  
  "date_uploaded": "2025-04-02T18:39:24.071298",  
  "latitude": null,  
  "longitude": null,  
  "average_hash": "ffffffe7c3030300",  
  "perceptual_hash": "a1a9da5a4da7243873c9b7964c79b1c3328e2f694692f9a71e4660bc371892e7",  
  "difference_hash": "e1f1e3cc9fa78e17",  
  "wavelet_hash_haar": "06001ff0fffffffffffffffffc7ff83f783f300700070007000f000f00000000",  
  "color_hash": "3ffeffffffff0fff00000079007a00fe07fd1ffe0000000000000007",  
  "reference_1_average_distance": 0.14412202380952382,  
  "reference_2_average_distance": 0.1390625,  
  "reference_3_average_distance": 0.14765625000000002,  
  "main_color_palette": [  
    "#f1f5fc",  
    "#19171b",  
    "#d7e4f8",  
    "#c5d5f5",  
    "#dedad8",  
    "#8e745d",  
    "#6e5d43",  
    "#a4907c",  
    "#433d2d",  
    "#c2b3a4"  
  ],  
  "color_averages": [  
    "#bccef3",  
    "#c3d3f4",  
    "#c8d7f6",  
    "#cddbf7",  
    "#c9d8f6",  
    "#c9d8f7",  
    "#c5d5f6",  
    "#c3d3f5",  
    "#c8d5f4",  
    "#cddcf9",  
    "#d0dffb",  
    "#d4e3fd",  
    "#d6e5fd",  
    "#dae7fd",  
    "#d9e6fd",  
    "#d5e3fc",  
    "#d6e3fb",  
    "#d6e2fa",  
    "#e1ecfc",  
    "#e5effd",  
    "#e9f1fe",  
    "#eef5fe",  
    "#f0f6fe",  
    "#f0f6fe",  
    "#eef4fe",  
    "#edf3fe",  
    "#f1f5fe",  
    "#f2f5fd",  
    "#f5f8fe",  
    "#f6f9ff",  
    "#d4d5d9",  
    "#c3bdbf",  
    "#eaecf0",  
    "#f5f9fe",  
    "#f3f7fe",  
    "#f2f6fe",  
    "#dddee4",  
    "#f0f2fa",  
    "#dfe2e9",  
    "#423c3d",  
    "#876056",  
    "#aaa6a9",  
    "#e6ecf8",  
    "#e4ebf7",  
    "#e1e9f4",  
    "#aca493",  
    "#d9d5cf",  
    "#8b8789",  
    "#695857",  
    "#463c41",  
    "#3d3c44",  
    "#877777",  
    "#dcdee3",  
    "#dbe2eb",  
    "#8f7c66",  
    "#b5a387",  
    "#5c453a",  
    "#574237",  
    "#19181c",  
    "#1a191f",  
    "#675148",  
    "#e3e2e4",  
    "#e8e8eb",  
    "#957f62",  
    "#957e6b",  
    "#a38c7b",  
    "#1f1d20",  
    "#161519",  
    "#28272e",  
    "#8b8784",  
    "#dfdad5",  
    "#dedad7",  
    "#8c7e59",  
    "#7c724c",  
    "#766b54",  
    "#151517",  
    "#161618",  
    "#161517",  
    "#201e1f",  
    "#717048",  
    "#8a895e"  
  ],  
  "labels_from_classifications_model": {  
    "Sky": 0.9999179840087891,  
    "Lake": 0.7732386589050293,  
    "Tree": 0.7308050394058228,  
    "Beach": 0.9501705169677734,  
    "Black": 0.9359815120697021,  
    "Cloud": 0.9739912748336792,  
    "Dress": 0.878562867641449,  
    "Plant": 0.9858454465866089,  
    "Smile": 0.9979339838027954,  
    "Water": 0.8801331520080566,  
    "White": 0.9997661709785461,  
    "Hiking": 0.8958868384361267,  
    "Mammal": 0.9999312162399292,  
    "Person": 0.9999992847442627,  
    "T-shirt": 0.9949390888214111,  
    "Clothing": 0.9999904632568359,  
    "Trousers": 0.725871741771698,  
    "Human arm": 0.9999643564224243,  
    "Human eye": 0.9978986978530884,  
    "Human body": 0.9697941541671753,  
    "Human face": 0.9999804496765137,  
    "Human hair": 0.9999617338180542,  
    "Human hand": 0.9998518228530884,  
    "Human head": 0.999870777130127,  
    "Human nose": 0.9996144771575928,  
    "Photograph": 1,  
    "Human mouth": 0.9991851449012756,  
    "Fashion accessory": 0.8672983050346375,  
    "Shoulder (Body Part)": 0.9642820954322815  
  },  
  "bounding_boxes_from_objects_model": null,  
  "bounding_boxes_from_faces_model": [  
    {  
      "bounding_box_width": 0.1523573100566864,  
      "bounding_box_height": 0.11407870054244995,  
      "bounding_box_left": 0.4261215925216675,  
      "bounding_box_top": 0.41424280405044556  
    }  
  ],  
  "number_of_faces": 1,  
  "blur_value": 99.99498222495207,  
  "feature_extraction_output": [  
    0,  
    0,  
    0,  
    0,  
    0,  
    0,  
    0.38699859380722046,  
    0,  
    0,  
    0,  
    0,  
    0,  
    0,  
    0.0908326730132103,  
    0,  
    0,  
    0,  
    0,  
    0.07744678109884262,  
    0,  
    0.6908239126205444,  
    0.19392050802707672,  
    0,  
    0,  
    0.5579236149787903,  
    0.28824347257614136,  
    0,  
    0.2417982965707779,  
    0,  
    0,  
    0,  
    0,  
    0.37164899706840515,  
    0.03587808832526207,  
    0,  
    0,  
    0,  
    0.21033912897109985,  
    0,  
    0,  
    0.3688454329967499,  
    0.21436230838298798,  
    0,  
    0.3189777135848999,  
    0,  
    0,  
    0,  
    0,  
    0,  
    0,  
    0,  
    0,  
    0,  
    0.023879587650299072,  
    0,  
    0,  
    0,  
    0.1303907334804535,  
    0.24560365080833435,  
    0.01963512785732746,  
    0,  
    0.4730318784713745,  
    0.05103312060236931,  
    0,  
    0.12674733996391296,  
    0,  
    0,  
    0,  
    0,  
    0.16479156911373138,  
    0,  
    0,  
    0.18081769347190857,  
    0.2541187107563019,  
    0.45901164412498474,  
    0,  
    0,  
    0,  
    0,  
    0.5119613409042358,  
    0,  
    0,  
    0,  
    0,  
    0.4795515537261963,  
    0,  
    0.4027553200721741,  
    0,  
    0,  
    0,  
    0,  
    0.33377885818481445,  
    0,  
    0.4629519283771515,  
    0,  
    0.07229748368263245,  
    0,  
    0,  
    0,  
    0,  
    0,  
    0.3683997690677643,  
    0,  
    0,  
    0,  
    0,  
    0,  
    0.7162480354309082,  
    0.3606220483779907,  
    0.5636001229286194,  
    0.5330051183700562,  
    0,  
    0.23860469460487366,  
    0,  
    0,  
    0,  
    0.02517329901456833,  
    0.4747059941291809,  
    0,  
    0.6298770308494568,  
    1.0355134010314941,  
    0,  
    0,  
    0,  
    0,  
    0.22418572008609772,  
    0,  
    0.19604964554309845  
  ],  
  "similar_photo_ids_high": [  
    1035654,  
    1035697  
  ],  
  "similar_photo_distances_high": [  
    0,  
    0.006136722397059202  
  ],  
  "similar_photo_ids_medium": [  
    1035657,  
    1035624  
  ],  
  "similar_photo_distances_medium": [  
    0.19949999999999998,  
    0.19949999999999998  
  ],  
  "similar_photo_ids_low": [  
    1035655  
  ],  
  "similar_photo_distances_low": [  
    0.28615108132362366  
  ],  
  "evidence_score": 0.927181388089548,  
  "face_score": 0.9885057471264368,  
  "content_score": 0.9801980198019802,  
  "aesthetic_score": 0.7821782178217822,  
  "similarity_set_ranking": 1,  
  "user_id": 8507,  
  "company_id": 8113,  
  "id": 1035654,  
  "project_table_name": "z-photos-8113-e603de61-da0b-4afe-ba3d-c32658e336fd"  
}
```

## Summary

* The MediaViz API provides different endpoints to access the MediaViz AI platform.  
* A successful authentication with the API grants tokens to the user. The refresh token is used to perform subsequent API calls.   
* Most API calls—such as curating for best photos—will occur at the Collection level.  
* A call to upload photos must also include selected model(s) to run.  
* A typical workflow to perform AI curation on a Collection proceeds like so: Authenticate > Photo Upload + Initial Model Run > Request Similarity Detection > Request Evidence Score > View Results.

## What’s Next?

* Check out [Key Concepts](https://github.com/mediaviz-api/mediaviz-api-quickstart/wiki/Key-Concepts) to understand terms commonly used in our API documentation and for working on our platform.  
* If you’re ready to experience the full power of MediaViz AI, dive into our full [API Reference](#) to see what other exciting automations you can perform with your media.