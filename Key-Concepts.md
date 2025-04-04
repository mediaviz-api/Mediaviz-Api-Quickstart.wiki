## Album
Whereas a Collection refers to a set of all photos uploaded by a user, an Album on our platform refers to a curated subset of photos in a Collection. A single  can contain many albums that are automatically created by MediaViz AI.

This feature helps users quickly create albums around similar themes without the need to make a human judgment on every photo manually.

Albums contain photos curated based on subject matter patterns. Albums may be grouped by our predefined set of categories including:

- Fun Photos
- Birthday
- Christmas
- Holidays
- Wedding
- Life Events
- Events
- Animals
- Activities
- Places
- Sports
- Outside Recreation
- Early Childhood
- Group Photos


## API Calls
The **MediaViz API** is a RESTful API with different endpoints. These endpoints typically return JSON metadata about collections, albums, and photos that have been processed by the MediaViz patented AI curation system.

### Base URL
The base address [https://api.mediaviz.ai](https://api.mediaviz.ai) is used to access the MediaViz API.

### Authorization
**User authentication** is required to make requests to the MediaViz API. Media assets uploaded, such as photos or images, are owned by their respective users and require proper authorization to access.

Typically, a user will log in to receive an access token and a refresh token.

**Most calls to the API will require providing the user’s refresh token.**


### Requests
Media assets—such as photos or collections—are accessed via standard HTTP requests to an API endpoint.

The MediaViz API uses the following methods:

| Method | Action |
|--------|--------|
| GET    | Retrieves assets |
| POST   | Creates assets |
| PUT    | Changes and/or updates assets |
| DELETE | Removes assets |


### Response Status Codes
Calls to the MediaViz API endpoints can return various status response codes.

**A 200 response means that a call has succeeded, whereas a 400-level or 500-level response usually means a request has failed.**

Here are some standard response codes on our platform and what they indicate:

| Status Code | Description |
|-------------|-------------|
| 200 | OK - The request has succeeded. |
| 400 | Bad Request - The request has invalid input or is missing required fields. |
| 401 | Unauthorized - The request failed authentication or an invalid token was provided. |
| 403 | Forbidden - The request is not allowed by the server. |
| 404 | Not Found - No data was found for the requested resource. |
| 409 | Conflict - A field with the same name already exists. |
| 422 | Unprocessable Content - The request was understood, but the server was unable to process it. |
| 500 | ServerError - An internal server error has occurred. |



## Authentication Tokens
User authentication is required to make requests to the MediaViz API.

A successful login will grant a user an access token and a refresh token.
<br/>
**Most calls to the API will require the refresh token.**

Please refer to our [Getting Started]() guide for an example of how to authenticate and retrieve these tokens.


## Collection
A **Collection** (or project) is a container that represents a single photo collection. A Collection is distinct and separate from all other photo collections associated with a user. Projects contain photos and belong to system users.

Most requests on media assets, such as uploading photos, running AI models, or curating for 
best photos, will be performed at the Collection level.

## Collection Month/Year
A **Collection month/year** is a chronological ordering in which the user’s photos are automatically separated into month/year categories (e.g., May 2025) as identified from the photos’ exif data.


## Evidence Score
The **evidence score** refers to a numerical score assigned to an individual photo when running a curation model on a Collection with MediaViz AI.

Our platform has the patented ability to assign a machine readable score inferring the meaningfulness and aesthetic qualities of any image in a Collection.

The evidence score is useful, for instance, when determining the [Top Photos](https://github.com/mediaviz-api/mediaviz-api-quickstart/wiki/Key-Concepts#top-photos) in a collection.

## Model
A **model** refers to AI analytics run on photos uploaded to a Collection. The MediaViz platform offers different models for different use cases.

These models include:

- Curation for Best Photos
- Similarity Detection
- Color Detection
- Face Detection
- Image Classification
- Blur Detection
- Similarity Detection
- Evidence Score

Our platform uses a configurable pipeline of various machine learning, algorithmic, and artificial intelligence models to generate a large range of photo analytics across many subject matter, composition, and aesthetic dimensions.

The pipeline behavior and models can be modulated through the API. These models include object classification, object recognition, blur values, color evaluation, similar image detection, and the patented ability to extract a machine readable score inferring the meaningfulness and aesthetic quality of any image in the collection for automated curation.

To access the curating abilities of the MediaViz platform, all available models must be selected in the configuration. However, if running a curation model is not needed, all other models can be independently chosen and combined into various sets of analytics to support various business purposes.

### Use Case Examples
For example, if the business purpose is to send large collections of structured image data to the Mediaviz API so that they can be automatically sorted into the best and worst images for a particular business purpose, the user would want to select all models to be applied to the given photos set when uploaded through the API.

However, if the business purpose is to match images to SKUs automatically, API users can analyze large sets of images and extract information from each image concerning its subject matter and overall composition, aesthetic, and similarity properties. These qualities could be used with the average color analysis to match a known set of images to a known set of product SKUs with known color-ways. This approach would match the most appropriate photography assets automatically to their ideal product containers. In summary, the MediaViz API can also be used to automate commerce and back-of-the-house processes with or without the platform’s curating abilities turned on.

Or, perhaps the analysis task only requires labeling of images to ensure they have a high clarity and understanding subject matter to separate poor photos from a usable set after a large photo shoot. In this instance, the API user could configure the API to return only object classification and blur level photo analytics to shorten analysis time and laser focus the platform on the intended business use case.

### Model Run Options via the MediaViz API
**Selecting which model(s) to run on a collection is required when uploading photos to the MediaViz platform. These two actions are tied together to align with the goal of processing media at the Collection level.**

To run models, developers can make API calls to endpoints in the [Collection section of our API Reference](https://github.com/mediaviz-api/mediaviz-api-quickstart/wiki/REFERENCE#project).


## Photo
A **Photo** on our platform is defined as any single multimedia image, whether it’s a photograph, a screenshot, a graphic, or other digital still image.

Requests made on individual photos include the ability to ask for predefined organized photo folders of like subject matter within a Collection, the ability to add photos to a project, the ability to add photos to a folder, the ability to run AI models to analyze the photos. In addition, it includes a full set of photo management functions, including reading and altering metadata, deleting photos, and getting photo status.

The [Photo endpoints in our API Reference](https://github.com/mediaviz-api/mediaviz-api-quickstart/wiki/REFERENCE#project) details how a developer can create, edit, alter, delete, and query for the details about a range of photo-centric features on the MediaViz Platform.

Individual photos exist as part of [Collections](https://github.com/mediaviz-api/mediaviz-api-quickstart/wiki/REFERENCE#project), and developers should note that many calls will occur at the Collection level.




## Photo Format
Photos uploaded via the MediaViz API must be in a specific format to be processed properly by our platform.

The methods below are supported at the moment.

A) The easiest method is to ensure that your photos are in **.jpg format** before uploading.

OR

B) Another method to deal with photos saved in other formats is to **convert photos to base64 encoding** before uploading.

Here’s a code snippet of how that might be accomplished with Python:

```python
base64_content = base64.b64encode(f.read()).decode('utf-8')
file_name = path.basename(file_path)
mime_type, _ = mimetypes.guess_type(file_name)
json = {
    "file_content": base64_content,
    "filename": file_name,
    "mimetype": mime_type
}
```


## Photo Metadata
**Photo metadata** refers to all existing photo data points, including exif, metadata, and photo quality/feature data points as created by the MediaViz platform.

Think keywords, captions, dates, locations, and even subjective qualities like “important” or “interesting.”

In short, it represents all the data fields that exist for a photo, or can be populated in the database for a given image file after running photo analysis.

## Photo Similarity
Photo Similarity refers to the normalized, calculated distance in visual similarity between one image and others in a Collection.

Users can run the **Similarity Detection** model to identify the level of similarity among photos in a Collection.

Users can fine-tune the Similarity Detection level when running this model. The level can be set to filter for photos that may be near-duplicates, high similarity in subject matter, or more broadly, similar in nature.

Running Similarity Detection is a prerequisite before running an Evidence model on a Collection. This order of operation ensures that curating for [Top Photos](https://github.com/mediaviz-api/mediaviz-api-quickstart/wiki/Key-Concepts#top-photos) in a Collection won’t pull in duplicates.


## Photo Status
**Photo status** refers to an uploaded photo’s level of completion as it’s processed through our platform’s AI model pipeline.

This endpoint is available in the [Photo section of our API Reference].

Since most analyses are performed at the Collection level, the API will check which Collection the photo has been uploaded to and return the progress of that model run on the entire Collection.

## Top Photos
**Top Photos** as used on the MediaViz platform refers to the most meaningful and aesthetically pleasing photos as evaluated by the AI model for a given collection, or subfolder, of photos.

Top Photos are curated by our platform’s AI models and presented to the user divided into three tiers: **Best 15% / Middle 70% / Worst 15%**.

To receive this analysis, a user will typically run an Evidence model on a Collection. Each photo will be analyzed by MediaViz AI and assigned an [evidence score](), which determines the photo’s rank according to this evaluation.

