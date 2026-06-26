# Background
FAM uses AWS CloudFront for serving web content and uses AWS API Gateway for backend access.
To be able to provide a consumer API for integrated applications FAM currently is utilizing existing CloudFront distribution with custom domain to provide API access to the applications.

# Current infrastructure and intention
* Desired to use existing custom domain (e.g., fam.nrs.gov.bc.ca) at existing CloudFront distribution (with certificate setup).
* CloudFront maps **/api** and forwards request to existing API Gateway lambda (WAF protected) to FAM backend.
* Existing REST API Gateway stage name is **v1** (might change this in the future)
* Python FastAPI backend lambda has route **external/v1/users** endpoint and the intent is for request from consumer api call with **/api/external/v1/users** to be able to search application users at FAM.

# Steps to setup CloudFront
### 1. Add new origin
   <img width="1885" height="304" alt="image" src="https://github.com/user-attachments/assets/8b898707-5d9d-4386-aded-e3cb1e26fe71" />
   <img width="1145" height="876" alt="image" src="https://github.com/user-attachments/assets/236f34f3-fd1e-48d6-acbb-f8d729e4fbea" />
   <img width="1066" height="520" alt="image" src="https://github.com/user-attachments/assets/2c46d587-0372-4e3d-87bf-a7606f545e31" />

   Leave the rest default.

### 2. Create a new Function at CloudFront and deploy the function
The purpose of this function is to **rewrite request URL path** before forwarding to API Gateway.
This is because our intention is to map the path **/api/*** at CloudFront to API Gateway api lambda. However, the existing API Gateway is having **stage name v1** with lambda router external/v1/users. So the API Gateway is expecting a path "/v1/external/v1/users" (note, the second v1 is the actual versioning at source code, the first v1 is just stage name; which wasn't chosen to be as a good name in the past). If CloudFront map the /api/* to API Gateway, it won't match API Gateway's expectation and miss. **The function will rewrite the path from api/external/v1/users to "/v1/external/v1/users" and so API Gateway can catch the request**.
   <img width="1913" height="424" alt="image" src="https://github.com/user-attachments/assets/2834172a-fb86-45ff-a486-2abfd714ceb4" />
   And the function code:
   ```
 function handler(event) {
     // NOTE: This example function is for a viewer request event trigger. 
     var request = event.request;
     
     // Rewrite /api/* to /v1/*
     if (request.uri.startsWith("/api/")) {
         request.uri = request.uri.replace("/api/", "/v1/");
     }
 
     return request;
 }
   ```
3. Add "Behavior" for the new origin.
   <img width="1760" height="463" alt="image" src="https://github.com/user-attachments/assets/281560e5-a424-48c2-8285-431b640a35d7" />
   <img width="1516" height="829" alt="image" src="https://github.com/user-attachments/assets/0edb512c-ea98-4a6c-9085-562f06b349a2" />
   Leave Additional Settings default.

4. Attach previous function to the Behavior and save
   <img width="1913" height="501" alt="image" src="https://github.com/user-attachments/assets/0d125b88-b16f-49bd-bc08-c279d1feee27" />


# CloudFront Architecture for multi-origins:
For complete detail of using custom domain at a AWS Distribution with different Origins (S3 and API Gateway), please see the Confluence reference: https://apps.nrs.gov.bc.ca/int/confluence/display/FSAST1/Consumer+API+Design