## Meeting Details
📆  Date: 24.11.2022

⌛   Duration: 16.00 -16.55

📍  Location/Platform: Google Meet

## Participants
- [X] [Artun Akdoğan](https://github.com/artun-akdogan)
- [X] [Yusuf Erdem Nacar](https://github.com/yusuferdemnacar)
- [X] [Mustafa Berk Turgut](https://github.com/mberkturgut)
- [X] [Beyza İrem Urhan](https://github.com/iremmer)

## Agenda
* Nacar's report on implementing edit Account 
* Discussing the convention of opening a branch: backend/feature/name_of_function  
* Discussing which error conditions to implement in the API document
* Discussing how to proceed implementing post/comment and labels
## Discussion
* Nacar showed us a demo of the edit account on editing and removing the first name.
* Berk asked if removing the email is allowed. Nacar showed that email can only be altered. 
* We discussed how to proceed with the problematic testcases implemented on edit account. Error is caused by how the syntax how the parameter is passed in patch method for the following tests:
  * birthdate
  * test success patch
* We discussed implementing the model and views of post/comment structure under an application called "content manager"
* Nacar showed an DBpedia ontologies chart based on a tree structure, to be used in labels.   

## Action Items
|#|Details|Responsible|Due Date|
|---|---|---|---|
|1|Nacar will hand decide whether to complete the api document or hand it over to Irem|Nacar|25.11.2022|
|2|To implement if conditions on user birthdate range on both register and edit account|İrem|29.11.2022|
|3|To implement edit password functionality under edit account|Nacar|29.11.2022|
|4|To create the content model|Nacar|29.11.2022|
|5|To initialize content manager, implement the functionalities in views & endpoints of content model|Artun and Berk|29.11.2022|



