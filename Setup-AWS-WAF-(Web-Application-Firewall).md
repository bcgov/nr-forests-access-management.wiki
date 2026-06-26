## Create ACL for WAF
* Go to the AWS WAF service, select the Web ACLs on the left, and then "Create web ACL"  
  <img width="1623" alt="Screen Shot 2023-07-26 at 2 13 44 PM" src="https://github.com/bcgov/nr-forests-access-management/assets/23131735/6c6963af-de3b-4efe-a020-cb3840d19a47">  

* The first step is creating the name, and select the resource type. We'll create two ACLs, one for CloudFont with global region, one for APIGateway with Canada region. The screenshot shows the example for the APIGateway ACL  
  <img width="913" alt="Screen Shot 2023-07-26 at 1 58 49 PM" src="https://github.com/bcgov/nr-forests-access-management/assets/23131735/c04d15c2-212d-4c74-8c92-69c55fa317d6">  

* And then we need to set some security rules. For our starting point, we'll select the following rules from the AWS managed rule groups:
  - Amazon IP reputation list ([AWS-AWSManagedRulesAmazonIpReputationList](https://us-east-1.console.aws.amazon.com/wafv2/homev2/web-acl/rule/fam-dev-waf-cloudfont/7cd1ce27-b7ef-46a6-b666-f9a6ed0bf4b2/AWS-AWSManagedRulesAmazonIpReputationList?region=global))  
  - Core rule set ([AWS-AWSManagedRulesCommonRuleSet](https://us-east-1.console.aws.amazon.com/wafv2/homev2/web-acl/rule/fam-dev-waf-cloudfont/7cd1ce27-b7ef-46a6-b666-f9a6ed0bf4b2/AWS-AWSManagedRulesCommonRuleSet?region=global))  
  - Known bad inputs ([AWS-AWSManagedRulesKnownBadInputsRuleSet](https://us-east-1.console.aws.amazon.com/wafv2/homev2/web-acl/rule/fam-dev-waf-cloudfont/7cd1ce27-b7ef-46a6-b666-f9a6ed0bf4b2/AWS-AWSManagedRulesKnownBadInputsRuleSet?region=global))  
  - Linux operating system ([AWS-AWSManagedRulesLinuxRuleSet](https://us-east-1.console.aws.amazon.com/wafv2/homev2/web-acl/rule/fam-dev-waf-cloudfont/7cd1ce27-b7ef-46a6-b666-f9a6ed0bf4b2/AWS-AWSManagedRulesLinuxRuleSet?region=global))  
  - SQL database ([AWS-AWSManagedRulesSQLiRuleSet](https://us-east-1.console.aws.amazon.com/wafv2/homev2/web-acl/rule/fam-dev-waf-cloudfont/7cd1ce27-b7ef-46a6-b666-f9a6ed0bf4b2/AWS-AWSManagedRulesSQLiRuleSet?region=global))  
  <img width="682" alt="Screen Shot 2023-07-26 at 1 59 04 PM" src="https://github.com/bcgov/nr-forests-access-management/assets/23131735/094cea86-2616-47fb-b6c5-bf26a468a0c7">  
  <img width="680" alt="Screen Shot 2023-07-26 at 1 59 57 PM" src="https://github.com/bcgov/nr-forests-access-management/assets/23131735/bfdef586-6215-4b79-b4c4-632c087209ca">  

* Default web ACL action is "allow"  
  <img width="850" alt="Screen Shot 2023-07-26 at 2 00 23 PM" src="https://github.com/bcgov/nr-forests-access-management/assets/23131735/7cd1df15-3d6a-420c-8617-d79251d23b48">  

* And then we just click next until finish create this ACL  


## Setup AWS WAF in CloudFont
* Find our cloudfont distribution click "Edit" for setting  
  <img width="1652" alt="Screen Shot 2023-07-26 at 2 37 00 PM" src="https://github.com/bcgov/nr-forests-access-management/assets/23131735/cc044901-bce5-4d47-aba7-c70a09cf6b68">  

* Choose the AWS WAF we created for cloudfont and then save changes  
  <img width="870" alt="Screen Shot 2023-07-26 at 2 38 11 PM" src="https://github.com/bcgov/nr-forests-access-management/assets/23131735/8a09bd22-2fb6-4251-9473-3a0e7c893f14">  



## Setup AWS WAF in ApiGateway 
* Go to "Stages" and "Settings" for our current version, select the AWS WAF we created for api gateway  
  <img width="1650" alt="Screen Shot 2023-07-26 at 2 39 02 PM" src="https://github.com/bcgov/nr-forests-access-management/assets/23131735/58d287ff-2e4d-4356-82f5-175f39ff7388">  


## Setup AWS WAF in Cognito
* We'll create a ACL WAF for Cognito with just the following three rules, cause the other two will block the access outside Canada (block our team members' access):  
  - Amazon IP reputation list ([AWS-AWSManagedRulesAmazonIpReputationList](https://us-east-1.console.aws.amazon.com/wafv2/homev2/web-acl/rule/fam-dev-waf-cloudfont/7cd1ce27-b7ef-46a6-b666-f9a6ed0bf4b2/AWS-AWSManagedRulesAmazonIpReputationList?region=global))  
  - Known bad inputs ([AWS-AWSManagedRulesKnownBadInputsRuleSet](https://us-east-1.console.aws.amazon.com/wafv2/homev2/web-acl/rule/fam-dev-waf-cloudfont/7cd1ce27-b7ef-46a6-b666-f9a6ed0bf4b2/AWS-AWSManagedRulesKnownBadInputsRuleSet?region=global))  
  - Linux operating system ([AWS-AWSManagedRulesLinuxRuleSet](https://us-east-1.console.aws.amazon.com/wafv2/homev2/web-acl/rule/fam-dev-waf-cloudfont/7cd1ce27-b7ef-46a6-b666-f9a6ed0bf4b2/AWS-AWSManagedRulesLinuxRuleSet?region=global))  
* We could add the WAF to Cognito from Cognito or just inside the WAF, the following show an example of adding WAF to Cognito from the WAF setting:
  <img width="1283" alt="Screen Shot 2023-08-01 at 11 38 16 AM" src="https://github.com/bcgov/nr-forests-access-management/assets/23131735/1e3fffca-a507-4764-b11c-15ef80bf1c00">


## How to test the WAF  
It's hard to test that for CloudFont because of the cache. We could only test the api gateway. So change the default web ACL action from "allow" to "block", and verify the api web page is no longer accessible, and the api call is not working anymore. 
