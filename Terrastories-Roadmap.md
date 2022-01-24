Updated on November 3, 2021.

_Please see our [Vision Statement](https://github.com/Terrastories/terrastories/wiki/Vision-Statement) to get a big picture sense of where we're heading as well._

**Note**: some of this work is fully scoped out and described in Github Issues, some of it is WIP (work in progress), and some projects are only in a conceptual phase. 
If you are interested in contributing to one of these projects but can't find any relevant issues, please [get in touch with us](https://github.com/Terrastories/terrastories/wiki/Join-the-conversation!)!

# Short term

_These are projects currently being worked on, or in the queue_

### **Bug Squashing: see issues tagged as [bug](https://github.com/Terrastories/terrastories/issues?q=is%3Aissue+is%3Aopen+label%3Abug)**

### Issues that need to be scoped out for Github tickets:

* Change `Topic`, `Language` field to allow multiple values instead of just one.
* Create `Caption` field in Stories and Places models; display in story cards and place marker popups, respectively.
* Create `Links` field for Stories; display in story cards.

### UX/UI

* Adding a new feature called a curriculum builder enabling users to create their own story lists ([epic: curriculum builder](https://github.com/Terrastories/terrastories/issues?q=is%3Aissue+is%3Aopen+label%3A%22epic%3A+curriculum+builder%22))

### Rails CMS

* Make it possible to add media content hosted elsewhere (ie YouTube, Vimeo) as an embed (issues need to be rewritten)
* Toggle to set which languages show up for a community [704](https://github.com/Terrastories/terrastories/issues/704)
* Permit users to log in / sign up with a username in addition to email [606](https://github.com/Terrastories/terrastories/issues/606)
* Set the Terrastories color scheme for a community in Theme [585](https://github.com/Terrastories/terrastories/issues/585)
* Improvements across the board for our Administrative dashboards / views ([epic: improve Administrate](https://github.com/Terrastories/terrastories/issues?q=is%3Aissue+is%3Aopen+label%3A%22epic%3A+improving+Administrate%22))

### Map

* Permit null values for the map bounding box in a Community theme [703](https://github.com/Terrastories/terrastories/issues/703)
* Add minimap and navigation controls to "Field Kit" (offline) mode [448](https://github.com/Terrastories/terrastories/issues/448), [447](https://github.com/Terrastories/terrastories/issues/447)
* Let's implement clustering for points on the map [579](https://github.com/Terrastories/terrastories/issues/579)
* Implementing Mapbox GL JS 2 (with 3D terrain rendering) as an option for online instances of Terrastories [618](https://github.com/Terrastories/terrastories/issues/618)

### Back end

* Create a more user-friendly "please wait, Terrastories is loading" screen when the app is still initializing (some work/documentation on this closed issue here [69](https://github.com/Terrastories/terrastories/issues/69)
* Resolving a set of issues/bugs with the importer (see also [epic: better csv importer error handling](https://github.com/Terrastories/terrastories/issues?q=is%3Aissue+is%3Aopen+label%3A%22epic%3A+better+csv+importer+error+handling%22)):
  * Allow rows without media attachment to upload [476](https://github.com/Terrastories/terrastories/issues/476)
  * Ensure that duplicate items cannot be added using the importer [224](https://github.com/Terrastories/terrastories/issues/224)
  * Make errors visible when the importer fails [268](https://github.com/Terrastories/terrastories/issues/268)
  * Add helpful notes about importing CSVs to Speakers and Places views in Administrate [589](https://github.com/Terrastories/terrastories/issues/589)


# Medium term

_These are projects that are relatively scoped out, and/or written up in tickets but not yet claimed or planned for development_

### UX/UI 

* Improving the presentation of Place marker popups (and enabling the user to enlarge the content to full screen) [350](https://github.com/Terrastories/terrastories/issues/350)
* Add coach marks / overlay for first load of the map [347](https://github.com/Terrastories/terrastories/issues/347)
* Implementing a new sidebar UI (as per this wireframe for [Desktop](https://drive.google.com/file/d/1rYXKAbidpudB-MXoOBceDVJmQ5vSu2ah/view?usp=sharing) and [Mobile](https://drive.google.com/file/d/104FZFtimivx4owGbghW7q-tNWaISCgL8/view?usp=sharing))
* Add visual "seen" cue to show which markers have been opened and which videos played [217](https://github.com/Terrastories/terrastories/issues/217)

### Rails CMS

* Make it possible to add PDFs to Story cards [403](https://github.com/Terrastories/terrastories/issues/403)
* Make it possible to play an audio file when opening a place marker [401](https://github.com/Terrastories/terrastories/issues/401), [402](https://github.com/Terrastories/terrastories/issues/402)
* Allow admin to set the different Filter categories ([more info here](https://docs.google.com/document/d/1FmWs9d-t5bM7RKLnPAeJ6ebMAJeuFXQ23JDXgIWVsEo/edit?usp=sharing))
* Add ability to export / backup data and assets via Administrate / UI ([more info here](https://docs.google.com/document/d/1FmWs9d-t5bM7RKLnPAeJ6ebMAJeuFXQ23JDXgIWVsEo/edit?usp=sharing))
* Granulated user permissions, making it possible to set the restricted stories per username, and allow for private stories created by and only visible to logged in user ([epic: granulated user permissions for stories](https://github.com/Terrastories/terrastories/issues?q=is%3Aissue+is%3Aopen+label%3A%22epic%3A+granulated+user+permissions+for+stories%22))
* Import media for online servers (issue to be written / scoped out)
* Set which optional fields are shown to a community (super-admin ability)
* Set which fields are used as filters for a community (super-admin ability)

### Map

* Add a map legend [174](https://github.com/Terrastories/terrastories/issues/174)
* Modify rotate button to allow switching between North and orientation defined by user [169](https://github.com/Terrastories/terrastories/issues/169)
* In addition to storied Place markers, add storied Place polygons to the map ([more info here](https://docs.google.com/document/d/1FmWs9d-t5bM7RKLnPAeJ6ebMAJeuFXQ23JDXgIWVsEo/edit?usp=sharing))

### Back end

* Complete tests coverage ([epic: tests](https://github.com/Terrastories/terrastories/issues?q=is%3Aissue+is%3Aopen+label%3A%22epic%3A+tests%22))


# Long term 

_These are ideas yet to be fully schematized, but a sense of where things are headed. The ideas can be individually scoped for a build-a-thon or seed funding_

* Public community mode and UI for accessing communities without logging in
* Redesign of Editor/admin back end UX/UI, with more of the core adding/editing functionality taking place directly on the map view (for example, adding points on the map, and editing stories) ([more info here](https://docs.google.com/document/d/1FmWs9d-t5bM7RKLnPAeJ6ebMAJeuFXQ23JDXgIWVsEo/edit?usp=sharing))
* Redesign and streamlining of CSV importer process
* Sharing between Terrastories communities
* Full screen toggle for stories (a view more centered around the stories than the map)
* Toggling between multiple layers / maps
* Ability to set map layers shown per story
* Incorporating Mapeo's offline map download script and workflow
* Synchronization between Terrastories instances (such as via p2p), or with a primary cloud instance
* Mobile application version of Terrastories
* "Elder in your pocket" geofencing notifications when you come in proximity to a place and want to hear the story
* Create or decide upon a better FOSS license ([more info here](https://docs.google.com/document/d/1FmWs9d-t5bM7RKLnPAeJ6ebMAJeuFXQ23JDXgIWVsEo/edit?usp=sharing))