## Meeting Details
📆  Date: 15.11.2022

⌛   Duration: 15.23 -16.50

📍  Location/Platform: CmpE Lounge

## Participants
- [X] [Artun Akdoğan](https://github.com/artun-akdogan)
- [ ] [Hakan Balık](https://github.com/LehabuL)
- [X] [Ali Kaan Biber](https://github.com/Aliqaan)
- [ ] [Yasir Dikbaş](https://github.com/yasirdikbas)
- [X] [Aral Dörtoğul](https://github.com/araldortogul)
- [X] [Ihsan Mert Atalay](https://github.com/ihsanmertatalay)
- [X] [Alp Eren İnceoğlu](https://github.com/aeren)
- [X] [Yusuf Erdem Nacar](https://github.com/yusuferdemnacar)
- [X] [Ramazan Bedirhan Pamukçuoğlu](https://github.com/BPamukcuoglu)
- [ ] [Berfin Şimşek](https://github.com/berfinsimsekk)
- [X] [Mustafa Berk Turgut](https://github.com/mberkturgut)
- [X] [Beyza İrem Urhan](https://github.com/iremmer)

## Agenda
* Discussing the structure of the home page of the application
* Reviewing the front-end and mobile
* Discussing the features to be implemented in the home feed
* Discussing the post object structure
## Discussion
* Mobile team presented a demo including login, NSFW content, upvote, sorting posts, blocking a user.
* We decided to have "view profile" feature that would get user information (username, profile picture, birthyear, description) of another user. 
* Bedirhan made a suggestion for the content structure (post & comment) to have a single vote endpoint with a parameter of (1 / -1) which would be used for upvote/downvote requests.
* Berk made the suggestion to store the upvote information as an "voted posts" field of the user, and vote count as a field of the content structure.
* Alp Eren suggested that doctor comments should be highlighted. 
* We decided that we do not need a seperate admin structure and we would use django admin for the admin functionalities, as approved by the TAs for other groups.
* Suzan hoca explained annotation as referring to some target resource (example: doctor highlighting the wrist of the person in a post visual and saying "This looks like ...") and told that we are expected to have annotations for written and visuals.
* Bedirhan suggested İrem to update delete user as soft delete by making isActive field of registered user false.
* We decided to have a symbol (i.e 🩺)  for doctor-type users next to their profile photo and nickname which will help distinguish the comments made by a doctor
## Action Items
|#|Details|Responsible|Due Date|
|---|---|---|---|
|1|Implementing voted posts within the user|||
|2|Implementing vote count within the content structure|||
|3||||



