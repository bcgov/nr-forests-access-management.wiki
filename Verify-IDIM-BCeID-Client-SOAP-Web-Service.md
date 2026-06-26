# Background
The purpose for FAM to use IDIM BCeID Client web service is the need to look up users (IDIR and Business BCeID) for assigning user roles. The service is a SOAP web service so it is XML based not REST. However, due to FAM is hosted on AWS platform and not in BC Gov's OpenShift platform with network boundary and security restrictions, FAM cannot make direct service call to the IDIM web service. In FAM there is a [IDIM-Proxy repo](https://github.com/bcgov/nr-fam-idim-lookup-proxy/settings/secrets/actions) component which is hosted on OpenShift platform and provides REST API for FAM to indirectly look up user information through IDIM web service. Developers might need to interface with IDIM BCeID web service for some troubleshooting purpose and make sure provided service from IDIM is working as intended.

# prerequisite
- Obtain latest **Developers Guide** - As of 2024-11, V2.10.0 version is attached here
[BCeID Client - New Web Services - Developers Guide - V2.10.0 (for BCeID WS V10).docx](https://github.com/user-attachments/files/17940508/BCeID.Client.-.New.Web.Services.-.Developers.Guide.-.V2.10.0.for.BCeID.WS.V10.docx) You need this to confirm service methods' spec and values.
- **Tool** to make webservice call - **SoapUI** or other tools that can make service calls.
- **VPN** connection tool - Like Cisco AnyConnect. You will need to connect with VPN into gov network to be able to make web service call. 
- Set of IDs and credentials for environments -
  - **Online Service ID** (OSID): This is a unique key given to each Online Service. This key will be used in conjunction with the service account to determine authorizations to access each method.
  - **Service account** credentials: Username/Password that you will need to add to the SOAP request auth header.
  - **Requester's User GUID**: One of the parameter required in SOAP field in request schema.
  
  **Note**, allowable methods to call depends on team's service agreements/rules established with IDIM Consulting.

For the above OSID and service account, you can find at [confluence page](https://apps.nrs.gov.bc.ca/int/confluence/display/FSAST1/External+Dependencies+Contact+List), on IDIM-Proxy OpenShift deployment yaml (project [e4ba30](https://console.apps.silver.devops.gov.bc.ca/project-details/ns/e4ba30-dev)). A copy of service account credentials can also be found at FAM's AWS Secret Manager (PROD space).

# Steps
#### Log into VPN:
- Connect with "vpn2.gov.bc.ca"

   ![image](https://github.com/user-attachments/assets/8c2bce59-13d9-46ae-baef-89ca27f027a3)
   ![image](https://github.com/user-attachments/assets/9f625570-38b2-41b1-90e2-ea7b7da384a3)

#### Open SOAP web service client tool:
   ![image](https://github.com/user-attachments/assets/88f23b29-4fb3-4f9c-a3ee-79fd8ed69826)
   ![image](https://github.com/user-attachments/assets/f9e002d9-c091-4fb0-81f6-cc19ae9b7735)

#### Create a new project (first time):
- Right click under 'Projects':
  
  ![image](https://github.com/user-attachments/assets/67dcc10f-6b06-4f9d-8754-93c1e56a3e5c)

- Select New SOAP Project and enter initial WSDL (depending on environment you are testing):

  ![image](https://github.com/user-attachments/assets/a5344a5b-315c-4cc3-bc92-c7001183f2cc)

  - The initial WSDL information can be found at Developer's guide:
    
    Web service sites:
    
    ![image](https://github.com/user-attachments/assets/7ba432fd-82fe-4527-871b-a7f5b2118d55)

    Web service:
   
    ![image](https://github.com/user-attachments/assets/4664aa67-836b-4004-9db6-f3e677f622c1)

- Enter basic auth credentials:
  Where to find credentials (environment specific) is mentioned above at prerequisite.
  ![image](https://github.com/user-attachments/assets/cbdfcc97-1967-42da-8446-412f9a67be23)

  Then you have the SOAP project setup:
  - Based on the WSDL, you will see a list of web service methods template in your view.

  ![image](https://github.com/user-attachments/assets/2fa6d84c-7f26-4d36-8c9c-d52972f5c76c)

#### Create a SOAP request:
- Expand the web service method from list panel and right click, choose "Clone Request".

  ![image](https://github.com/user-attachments/assets/840a0947-7ebe-4c32-8b8e-b7a6ef473443)

- It will show the editor view for the SOAP template:

  ![image](https://github.com/user-attachments/assets/e548f619-3843-4969-a172-08ecbe9aac62)

- Enter values for required fields. This has to be based on Developer's guide for service method you are targeting.

  ![image](https://github.com/user-attachments/assets/1f97ee25-137e-4861-8e2a-5bf84a4b8ca3)

- Don't forget to enter auth credentials. At the bottom left of editor view, you will find "**Auth**" tab. Choose "**Basic**" type.

  ![image](https://github.com/user-attachments/assets/f4629f95-5481-405e-9cc3-0f38025eb4b0)

  ![image](https://github.com/user-attachments/assets/75e7f1dc-7ab0-4168-b71d-75fbc9dd246b)

- Click run button (top left triangle) and get the result:
 
  ![image](https://github.com/user-attachments/assets/233ad3a4-fe95-4f4c-af64-084962986ad7)

  ![image](https://github.com/user-attachments/assets/c71fe74e-4943-4b8d-bf7d-9a605013f7e2)


# Web Service request Scenarios:
- IDIR user looks up IDIR user:
  ```
  <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:v10="http://www.bceid.ca/webservices/Client/V10/">
   <soapenv:Header/>
   <soapenv:Body>
      <v10:getAccountDetail>
         <!--Optional:-->
         <v10:accountDetailRequest>
            <!--Optional:-->
            <v10:onlineServiceId>6A8D-D3D9-68AA-4FAE</v10:onlineServiceId>
            <v10:requesterAccountTypeCode>Internal</v10:requesterAccountTypeCode>
            <!--Optional:-->
            <!--v10:requesterUserId>?</v10:requesterUserId-->
            <!--Optional:-->
            <v10:requesterUserGuid>requester_user_guid_value_[can be found from AWS Cognito user pool]</v10:requesterUserGuid>
            <!--Optional:-->
            <v10:userId>CMENG</v10:userId>
            <!--Optional:-->
            <!--v10:userGuid>?</v10:userGuid-->
            <v10:accountTypeCode>Internal</v10:accountTypeCode>
         </v10:accountDetailRequest>
      </v10:getAccountDetail>
   </soapenv:Body>
  </soapenv:Envelope>
  ```

- IDIR user looks up BCeID user:
  ```
  <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:v10="http://www.bceid.ca/webservices/Client/V10/">
   <soapenv:Header/>
   <soapenv:Body>
      <v10:getAccountDetail>
         <!--Optional:-->
         <v10:accountDetailRequest>
            <!--Optional:-->
            <v10:onlineServiceId>6A8D-D3D9-68AA-4FAE</v10:onlineServiceId>
            <v10:requesterAccountTypeCode>Internal</v10:requesterAccountTypeCode>
            <!--Optional:-->
            <!--v10:requesterUserId>?</v10:requesterUserId-->
            <!--Optional:-->
            <v10:requesterUserGuid>requester_user_guid_value_[can be found from AWS Cognito user pool]</v10:requesterUserGuid>
            <!--Optional:-->
            <v10:userId>LOAD-3-TEST</v10:userId>
            <!--Optional:-->
            <!--v10:userGuid>?</v10:userGuid-->
            <v10:accountTypeCode>Business</v10:accountTypeCode>
         </v10:accountDetailRequest>
      </v10:getAccountDetail>
   </soapenv:Body>
  </soapenv:Envelope>
  ```


- Business BCeID user looks up Business BCeID user:
  ```
  <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:v10="http://www.bceid.ca/webservices/Client/V10/">
   <soapenv:Header/>
   <soapenv:Body>
      <v10:getAccountDetail>
         <!--Optional:-->
         <v10:accountDetailRequest>
            <!--Optional:-->
            <v10:onlineServiceId>6A8D-D3D9-68AA-4FAE</v10:onlineServiceId>
            <v10:requesterAccountTypeCode>Business</v10:requesterAccountTypeCode>
            <!--Optional:-->
            <!--v10:requesterUserId>?</v10:requesterUserId-->
            <!--Optional:-->
            <v10:requesterUserGuid>532905DE0AA24923AE535428F171BF13</v10:requesterUserGuid>
            <!--Optional:-->
            <v10:userId>TEST-3-LOAD-CHILD-1</v10:userId>
            <!--Optional:-->
            <!--v10:userGuid>?</v10:userGuid-->
            <v10:accountTypeCode>Business</v10:accountTypeCode>
         </v10:accountDetailRequest>
      </v10:getAccountDetail>
   </soapenv:Body>
  </soapenv:Envelope>
  ```