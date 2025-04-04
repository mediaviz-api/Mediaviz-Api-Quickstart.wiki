
# REFERENCE

## 📂 API top-level Categories
- [Users](#users)
- [Token](#token)
- [Collection (Project)](#collection-project)
- [Run History](#run-history)
- [Photo](#photo)
- [Email](#email)

---

# Descriptions for Top-Level Categories

```yaml
tags:
  - name: Users
    description: User administration
  - name: Token
    description: API access token
  - name: Project
    description: Manage a Collection
  - name: Run
    description: View model run history on a Collection
  - name: Photo
    description: Manage photos in a Collection
  - name: Health
    description: Internal use only
  - name: Email
    description: Account verification
  - name: Moments
    description:
```

---



## Users

<table style="width: 100%">
  <thead>
    <tr>
      <th>Endpoint</th>
      <th>Endpoint Description</th>
      <th>Parameter Description</th>
      <th>Return Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>POST /api/v1/users/</code><br>Create New User</td>
      <td>Creates a new user with the provided details. Typically used during user registration or when adding new users via an administrative interface.</td>
      <td>–</td>
      <td>Returns a JSON object containing the user’s details.</td>
    </tr>
    <tr>
      <td><code>POST /api/v1/users/new_internal_admin</code><br>Create Mediaviz Super Admin</td>
      <td>Creates a new super administrator account within the MediaViz platform. This endpoint should be restricted to authorized systems or personnel. The newly created super admin will have enhanced permissions and access to all system functionalities.</td>
      <td>–</td>
      <td>–</td>
    </tr>
    <tr>
      <td><code>POST /api/v1/users/new_company</code><br>Create New User and Company</td>
      <td>Creates a new user along with their company profile. For onboarding new clients where both user and company information need to be registered at the same time.</td>
      <td>–</td>
      <td>Returns a JSON object with details on both the newly created company and user.</td>
    </tr>
    <tr>
      <td><code>POST /api/v1/user/change_password</code><br>Change User Password</td>
      <td>Allows a user to change their current password. The user must supply their current password along with the new password. This endpoint is useful for both routine password changes and security updates.</td>
      <td>–</td>
      <td>Returns a message that the password was changed successfully.</td>
    </tr>
    <tr>
      <td><code>GET /api/v1/users/{user_id}</code><br>Get User</td>
      <td>Retrieves user details for a given user ID. This endpoint is useful for fetching profile information, role, and account metadata for a user.</td>
      <td><code>{user_id}</code><br>The unique identifier of the user to retrieve.</td>
      <td>Returns a JSON object with user details, including the unique user ID and, if present, the associated company ID.</td>
    </tr>
    <tr>
      <td><code>PUT /api/v1/users/{user_id}</code><br>Update User</td>
      <td>Updates the specified user’s information. It is typically used to modify profile information, role assignments, or other mutable user attributes. Only the fields provided in the request body will be modified, leaving all other user attributes unchanged.</td>
      <td><code>{user_id}</code><br>The unique identifier of the user to update.</td>
      <td>Returns a JSON object with the updated user details.</td>
    </tr>
    <tr>
      <td><code>GET /api/v1/users/company/{company_id}</code><br>Get All Users By Company</td>
      <td>Retrieves all user accounts linked to the specified company. It is useful for administrators or company managers who need to view or manage the user accounts under a given company profile.</td>
      <td><code>{company_id}</code><br>The unique identifier of the organization to retrieve.</td>
      <td>The returned user details typically include basic profile information such as email, name, role, and account status.</td>
    </tr>
    <tr>
      <td><code>DELETE /api/v1/users/delete/{user_id}</code><br>Delete User</td>
      <td>Deletes the specified user account identified by user ID. It is intended for use by administrators or authorized personnel who need to remove user accounts from the MediaViz platform. This operation is irreversible, and the associated user data will be permanently removed from the system. Use caution when performing this action.</td>
      <td>
        <code>{user_id}</code><br>The unique identifier of the user to remove.<br><br>
        <code>{new_company_owner_id}</code><br>Optional – If deleting the primary user of a company account, the unique identifier of the user to become the new primary.
      </td>
      <td>Returns the provided user ID upon successful deletion.</td>
    </tr>
  </tbody>
</table>


---

## Token

<table style="width: 100%"> <thead> <tr><th>Endpoint</th><th>Description</th><th>Parameters</th><th>Returns</th></tr> </thead> <tbody> <tr><td><code>POST /api/v1/token/</code></td><td>Authenticates a user by verifying their login credentials. This endpoint is commonly used during the login process for the application. </td><td>–</td><td>Returns both an access token and a refresh token that can be used to authenticate subsequent API requests</td></tr> <tr><td><code>POST /api/v1/token/refresh</code></td><td>Refreshes an expired or about-to-expire access token by verifying the provided refresh token. When an access token expires, the refresh token can be used to generate a new one, ensuring continuous access to protected resources without requiring the user to re-authenticate.<br>Refreshes an expired access token using a refresh token.</td><td>–</td><td>Upon successful verification, the API issues a new access token and a new refresh token, along with details such as the token's expiration time.</td></tr> <tr><td><code>POST /api/v1/logout</code></td><td>Invalidates the currently active access token, effectively ending the user’s session. Typically used as part of the logout process to enhance security and prevent unauthorized use after a user’s session has ended.<br>Invalidates the currently active access token.</td><td>–</td><td>–</td></tr> <tr><td><code>DELETE /api/v1/admin/users/{user_id}/revoke-tokens</code></td><td>Revokes all active access tokens for a specific user. This endpoint is typically used by administrators to forcibly log a user out of all sessions (for example, when suspicious activity is detected or when a user's permissions have changed). Once revoked, all previously issued tokens for that user will no longer grant access to protected resources. This operation forces the user to re-authenticate, ensuring that any compromised or outdated tokens are rendered invalid.<br>Revokes all active access tokens for a user.</td><td>{user_id}<br>The unique identifier of the user to revoke access tokens for.</td><td>–</td></tr> </tbody> </table>

---

## Project

<table style="width: 100%"> <thead> <tr> <th style="width: 15%">Endpoint</th> <th style="width: 35%">Description</th> <th style="width: 25%">Parameters</th> <th style="width: 25%">Returns</th> </tr> </thead> <tbody> <tr> <td><code>POST /api/v1/projects/</code><br>Create Collection (project)</td> <td>Creates a new Collection (project). Collections are used to associate assets such as photos, organize work, and manage workflows. This endpoint registers a new project and accepts a JSON payload containing project meta. Once created, the Collection (project) can be managed through subsequent API calls.</td> <td>–</td> <td>Returns a JSON object containing the newly created collection’s details, such as the <code>project_table_name</code> identifier.</td> </tr> <tr> <td><code>GET /api/v1/projects/user</code><br>Get User Collections</td> <td>Retrieves all Collections (projects) linked to the authenticated user. The response returns project metadata such as project ID, name, description, and timestamps. This endpoint is useful for user dashboards or project management interfaces where a user needs an overview of their projects.</td> <td>–</td> <td>Returns details on all of a user’s associated Collections, such as their <code>project_table_name</code> and description.</td> </tr> <tr> <td><code>GET /api/v1/projects/admin</code><br>Get Admin Collections</td> <td>Retrieves all Collections (projects) available. It is filtered for all administrators who need to view, manage, or audit projects within the system. This endpoint is restricted to users with administrative privileges. It supports optional pagination and filtering parameters to manage the results.</td> <td>–</td> <td>Returns details on all of an admin’s associated Collections, including <code>project_table_name</code> and descriptions. This includes all of the admin’s individually owned Collections as well as all non-private Collections owned by other users from their company.</td> </tr> <tr> <td><code>GET /api/v1/projects/{project_id}</code><br>Get Collection by Id</td> <td>Fetches details for a Collection. Typically used for project detail pages, editing workflows, or auditing project information.</td> <td><code>{project_id}</code><br>The unique identifier of the Collection (project) to pull details for.</td> <td>Returns details of the specified collection, including its ID, name, <code>project_table_name</code>, and description.</td> </tr> <tr> <td><code>PUT /api/v1/projects/{project_id}</code><br>Update Collection</td> <td>Updates an existing Collection to edit project metadata like name, description, type, and dates, or any custom fields. Partial updates are supported; only the fields included in the request will be modified.</td> <td><code>{project_id}</code><br>The unique identifier of the Collection (project) to update.</td> <td>Returns details of the updated Collection, including its name, <code>project_table_name</code>, and description.</td> </tr> <tr> <td><code>DELETE /api/v1/projects/{project_id}</code><br>Delete Collection</td> <td>Deletes the Collection. This operation permanently deletes the Collection and all its related data from the system. It is typically used by admins or owners when a project is no longer needed. Use this endpoint with caution, as this action is irreversible.</td> <td><code>{project_id}</code><br>The unique identifier of the Collection (project) to delete.</td> <td>Returns the provided Collection’s ID upon successful deletion.</td> </tr> <tr> <td><code>GET /api/v1/projects/directory/{directory}</code><br>Get Collection by Directory</td> <td>Retrieves the Collection associated with the specified directory. This method helps a user quickly filter projects based on their location, which may represent a category, team folder, or custom organization schema.</td> <td><code>{directory}</code><br>The directory identifier to filter projects.</td> <td>Returns details of the specified Collection, including its ID, name, <code>project_table_name</code>, and description.</td> </tr> <tr> <td><code>PUT /api/v1/projects_photos/{table_name}</code><br>Update Collection Photo Count</td> <td>Updates the photo count of the Collection to match the current number of photos in the database associated with the collection. Typically used after uploads complete for a collection.</td> <td><code>{table_name}</code><br>The unique identifier of the Collection to be updated.</td> <td>Returns the updated Collection photo count.</td> </tr> <tr> <td><code>GET /api/v1/projects_similarity/{project_table_name}/level/{level}</code><br>Request Collection Similarity</td> <td>Requests the system to run a similarity analysis on a Collection. It is used to analyze and group photos based on visual or metadata similarity, allowing users to quickly identify clusters of related images within their project.</td> <td> <code>{project_table_name}</code><br>The unique identifier of the Collection to be analyzed.<br> <code>{level}</code><br>The level of photo similarity to check for. Possible values: low, medium, high. </td> <td>Returns a message <code>"ok: true"</code> to indicate initiation of the model run.</td> </tr> <tr> <td><code>GET /api/v1/projects_evidence/{project_table_name}</code><br>Request Collection Evidence</td> <td>Requests the system to run evidence scoring to determine the best photos in a Collection based on a multi-dimensional evidence score. This endpoint allows users to quickly identify high-quality and contextually relevant photos within their project, as determined by advanced algorithms from the patented MediaViz AI curation system.</td> <td><code>{project_table_name}</code><br>The unique identifier of the Collection to be analyzed.</td> <td>Returns a message <code>"ok: true"</code> to indicate initiation of the model run.</td> </tr> <tr> <td><code>GET /api/v1/projects_topic/{project_table_name}</code><br>Request Collection Topic</td> <td>Fetches topic labels (i.e., the pre-organized folders and sub-folders) for a given Collection. The system analyzes photos and pre-organizes them into reasonable categories (topics). Typical topics include Holidays, Activities, Religion, Animals, Fun Times, Group Photos, Graduation, Weddings, Newborns, Sports, and other common life events or human activities.</td> <td><code>{project_table_name}</code><br>The unique identifier of the Collection to be analyzed.</td> <td>The returned data includes the topic (category) and other relevant information that can be used to index or organize images in any UI client or third-party system.</td> </tr> <tr> <td><code>GET /api/v1/projects_topic/topics/{project_table_name}</code><br>Request Collection Topic List</td> <td>Fetches the list of images for each of the topic categories previously generated by the Request Topic (topic endpoint). In other words, for each topic category — such as Holidays, Activities, Graduation, etc. — this endpoint provides detailed information about the images (such as image IDs and any custom metadata) that belong to that topic. This data can be used by UI clients or third-party systems to display the images.</td> <td><code>{project_table_name}</code><br>The unique identifier of the Collection to be analyzed.</td> <td>Returns the detailed image list for each topic for third-party use or client-side display.</td> </tr> </tbody> </table>

---

## Run History

<table style="width: 100%"> <thead> <tr> <th>Endpoint</th> <th>Description</th> <th>Parameters</th> <th>Returns</th> </tr> </thead> <tbody> <tr> <td><code>POST /api/v1/runs/</code><br>Create Run</td> <td>Creates a Collection run object that stores project id, models selected, and similarity level chosen. Typically used for recording what models were run when a Collection was created.</td> <td>–</td> <td>–</td> </tr> <tr> <td><code>GET /api/v1/runs/{run_id}</code><br>Get Run</td> <td>Retrieves a Collection run object. Useful for viewing what models were run on a Collection, such as when uploading a new photo to an existing Collection.</td> <td><code>{run_id}</code><br>The unique identifier of the Collection run.</td> <td>Returns a JSON object detailing which models were run on a collection.</td> </tr> <tr> <td><code>PUT /api/v1/runs/{run_id}</code><br>Update Run</td> <td>Internal use only.</td> <td><code>{run_id}</code><br>The unique identifier of the Collection run.</td> <td>–</td> </tr> <tr> <td><code>DELETE /api/v1/runs/{run_id}</code><br>Delete Run</td> <td>Internal use only.</td> <td><code>{run_id}</code><br>The unique identifier of the Collection run.</td> <td>–</td> </tr> <tr> <td><code>GET /api/v1/runs/project/{project_id}</code><br>Get Project Runs</td> <td>Internal use only.</td> <td><code>{project_id}</code></td> <td>–</td> </tr> </tbody> </table>

---

## Photo

<table style="width: 100%">
  <thead>
    <tr>
      <th>Endpoint</th>
      <th>Description</th>
      <th>Parameters</th>
      <th>Returns</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>POST /api/v1/photos/{table_name}</code><br>Add Photo to Collection</td>
      <td>❌ No longer active — add photo functionality is now instead provided by AWS API Gateway.</td>
      <td><code>{table_name}</code><br>The name of the Collection containing the photo(s).</td>
      <td>Returns a JSON object with photo details, including metadata and results of model analysis from previously executed model runs.</td>
    </tr>
    <tr>
      <td><code>GET /api/v1/photos/{table_name}/{photo_id}</code><br>Get Photo from Collection</td>
      <td>Retrieve a specific photo from a Collection (project) via ID.</td>
      <td>
        <code>{table_name}</code><br>The name of the Collection containing the photo.<br>
        <code>{photo_id}</code><br>The unique identifier of the photo to retrieve.
      </td>
      <td>Returns the photo ID.</td>
    </tr>
    <tr>
      <td><code>DELETE /api/v1/photos/{table_name}/{photo_id}</code><br>Delete Photo from Collection</td>
      <td>Remove a specific photo from a Collection (project) via ID.</td>
      <td>
        <code>{table_name}</code><br>Name of the Collection.<br>
        <code>{photo_id}</code><br>Unique ID of the photo to delete.
      </td>
      <td>Returns the photo ID upon successful deletion.</td>
    </tr>
    <tr>
      <td><code>GET /api/v1/photos/{table_name}/sort/{asc_or_desc}</code><br>Get Photos from Collection</td>
      <td>Retrieve all photos in a Collection, sorted by date taken (ascending or descending).</td>
      <td>
        <code>{table_name}</code><br>Name of the Collection.<br>
        <code>{asc_or_desc}</code><br>Use 'asc' for oldest to newest or 'desc' for newest to oldest.
      </td>
      <td>Returns a list of photo IDs in sort order.</td>
    </tr>
    <tr>
      <td><code>GET /api/v1/photos_top/{table_name}</code><br>Get Top Photos from Collection</td>
      <td>Retrieve the Best 15%, Middle 70%, and Worst 15% photos from a Collection, sorted by evidence score.</td>
      <td><code>{table_name}</code><br>Name of the Collection containing photos to score.</td>
      <td>Returns a JSON object: <code>{ best: [], middle: [], worst: [] }</code></td>
    </tr>
    <tr>
      <td><code>GET /api/v1/photos_top/{table_name}/sort/{asc_or_desc}</code><br>Get Top Photos from Collection by Date</td>
      <td>Same as above, but within each category (Best, Middle, Worst) the photos are sorted by date taken.</td>
      <td><code>{asc_or_desc}</code><br>Use 'asc' or 'desc' to sort within each score category.</td>
      <td>Returns a JSON object: <code>{ best: [], middle: [], worst: [] }</code></td>
    </tr>
    <tr>
      <td><code>GET /api/v1/photo_month_years/{table_name}</code><br>Get Month/Years from Collection</td>
      <td>Retrieve all month-year pairs in a Collection that contain photos.</td>
      <td><code>{table_name}</code></td>
      <td>Returns a list of month-year pairs, useful for follow-up calls.</td>
    </tr>
    <tr>
      <td><code>GET /api/v1/photos/{table_name}/month/{month}/year/{year}/sort/{asc_or_desc}</code><br>Get Photos for Month/Year from Collection</td>
      <td>Retrieve photos from a specific month and year, sorted by date (ascending or descending).</td>
      <td>
        <code>{table_name}</code>, <code>{month}</code>, <code>{year}</code>, <code>{asc_or_desc}</code>
      </td>
      <td>Returns a JSON list of photo IDs.</td>
    </tr>
    <tr>
      <td><code>GET /api/v1/photos/{table_name}/month/{month}/year/{year}/top</code><br>Get Top Photos from Collection for Month/Year</td>
      <td>Retrieve the Best 15%, Middle 70%, and Worst 15% photos from a specific month-year, sorted by evidence score.</td>
      <td><code>{table_name}</code>, <code>{month}</code>, <code>{year}</code></td>
      <td>Returns top/mid/worst photos in JSON.</td>
    </tr>
    <tr>
      <td><code>GET /api/v1/photos/{table_name}/month/{month}/year/{year}/top/sort/{asc_or_desc}</code><br>Get Top Photos for Month/Year by Date</td>
      <td>Same as above, but each category is sorted by date.</td>
      <td><code>{asc_or_desc}</code><br>Use 'asc' or 'desc' for sorting within categories.</td>
      <td>Returns sorted top/mid/worst lists in JSON.</td>
    </tr>
    <tr>
      <td><code>GET /api/v1/photos/{table_name}/date_taken/none</code><br>Get Photos from Collection with No Date Taken</td>
      <td>Retrieve all photos in a Collection that do not have an associated date taken.</td>
      <td><code>{table_name}</code></td>
      <td>Returns a list of photo IDs.</td>
    </tr>
    <tr>
      <td><code>GET /api/v1/photos/{table_name}/date_taken/none/top</code><br>Get Top Photos from Collection with No Date Taken</td>
      <td>Retrieve Best/Middle/Worst for photos without date taken, sorted by evidence score.</td>
      <td><code>{table_name}</code></td>
      <td>Returns top/mid/worst JSON.</td>
    </tr>
    <tr>
      <td><code>GET /api/v1/photos_album/{table_name}/type/{album}/sort/{asc_or_desc}</code><br>Get Album Photos from Collection by Date</td>
      <td>Retrieve photos from a specific album, sorted by date.</td>
      <td><code>{table_name}</code>, <code>{album}</code>, <code>{asc_or_desc}</code></td>
      <td>Returns a JSON list of photo IDs.</td>
    </tr>
    <tr>
      <td><code>GET /api/v1/photos_album/{table_name}/type/{album}/top</code><br>Get Top Album Photos</td>
      <td>Retrieve Best/Middle/Worst 15% from a specific album by score.</td>
      <td><code>{table_name}</code>, <code>{album}</code></td>
      <td>Returns JSON of best/middle/worst photo IDs.</td>
    </tr>
    <tr>
      <td><code>GET /api/v1/photos_album/{table_name}/type/{album}/top/sort/{asc_or_desc}</code><br>Get Top Album Photos by Date</td>
      <td>Same as above, but sorted within categories.</td>
      <td><code>{table_name}</code>, <code>{album}</code>, <code>{asc_or_desc}</code></td>
      <td>Returns sorted top/mid/worst photo IDs.</td>
    </tr>
    <tr>
      <td><code>GET /api/v1/photos_project/{table_name}</code><br>Get Collection Thumbnail</td>
      <td>Retrieve the primary thumbnail used for a Collection.</td>
      <td><code>{table_name}</code><br>The unique identifier of the Collection.</td>
      <td>Returns the photo ID of the first sequential image in the Collection.</td>
    </tr>
    <tr>
      <td><code>GET /api/v1/photos_project/{table_name}/upload_status/{model_name}</code><br>Get Photo Upload Status</td>
      <td>
        Retrieve the percentage completion for a model run on a Collection. Useful after new photos have been uploaded.<br><br>
        <strong>Possible values for model_name:</strong> image_comparison_model, blur_model, colors_model, face_recognition_model, feature_extraction_model, image_classification_model, similarity_model, evidence_model.
      </td>
      <td><code>{table_name}</code>, <code>{model_name}</code></td>
      <td>Returns a float from 0 to 1 (1 = 100% complete).</td>
    </tr>
    <tr>
      <td><code>PUT /api/v1/photos_update</code><br>Update Photo</td>
      <td>Updates a photo in a Collection with the details given. Partial updates are allowed.</td>
      <td><code>{table_name}</code><br><code>{photo_id}</code><br>The photo to update.</td>
      <td>Returns the ID of the updated photo.</td>
    </tr>
  </tbody>
</table>

---

## Email

<table style="width: 100%"> <thead> <tr> <th>Endpoint</th> <th>Description</th> <th>Parameters</th> <th>Returns</th> </tr> </thead> <tbody> <tr> <td><code>POST /api/v1/request-email-verification</code><br>Request Email Verification</td> <td>Requests a verification email from the server to confirm a user’s email address. Typically used during the creation of new user accounts.</td> <td><code>{email}</code><br>The email address of the new user.</td> <td>Returns a message that says a verification email was sent successfully.</td> </tr> <tr> <td><code>POST /api/v1/verify-email/{token}</code><br>Verify Email</td> <td>Verifies email address based on the token that was provided. Typically used during the creation of new user accounts.</td> <td><code>{token}</code><br>A JSON Web Token (JWT) used to authenticate subsequent API requests.</td> <td>–</td> </tr> <tr> <td><code>POST /api/v1/request-password-reset</code><br>Request Password Reset</td> <td>Requests a password reset verification code to be sent to the user's email. Typically called when a user has forgotten their password.</td> <td><code>{email}</code><br>The email address of the user to reset password on.</td> <td>Returns a message that the password was reset successfully.</td> </tr> <tr> <td><code>POST /api/v1/validate-token</code><br>Validate Token</td> <td>Validates a token as valid/invalid without using the token. Typically used to confirm that a user is allowed to reset a password before allowing them to do so. Not strictly required when doing a password reset via API.</td> <td>–</td> <td>–</td> </tr> <tr> <td><code>POST /api/v1/reset-password</code><br>Reset Password</td> <td>Resets a user’s password using the provided token.</td> <td>–</td> <td>–</td> </tr> <tr> <td><code>DELETE /api/v1/admin/email_tokens/by_user/{user_id}</code><br>Delete User Email Tokens</td> <td>Internal use only.<br><br>Eventually will need to comment out of user-facing API docs, since it's an Admin only function!</td> <td><code>{user_id}</code><br>The unique identifier of the user.</td> <td>–</td> </tr> </tbody> </table>