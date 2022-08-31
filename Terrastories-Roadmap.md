Updated on August 31, 2022.

_Please see our [Vision Statement](https://github.com/Terrastories/terrastories/wiki/Vision-Statement) to get a big picture sense of where we're heading as well._

**Note**: We are currently undergoing a [major refactor](https://github.com/Terrastories/terrastories/issues/720) and the roadmap will shift substantially when completed. The work listed below still reflects what we are planning, but may have to be rescoped.  

Issues marked as `ATALM` are in scope of a currently funded project with a dedicated software developer working on them.

If you are interested in contributing to one of these projects but can't find any relevant issues or don't know where to start, please [get in touch with us](https://github.com/Terrastories/terrastories/wiki/Join-the-conversation!)!

# 2022 Roadmap Goals

### Refactor

* Separate React from Rails back end (ATALM)
* Improve installation workflow / convenience scripts (ATALM)
* Improve offline mode onboarding (ATALM)
* Build new admin UI (ATALM)

### Rails CMS

* Data structures
  * Change `Topic`, `Language`, `Type of Place` field to allow multiple values (tags) instead of just one (ATALM)
  * Create `Caption` field in Stories and Places models; display in story cards and place marker popups below photos, respectively (ATALM)
  * Create `Links` nested fields for Stories (starting with one, and ability to add more); display as bullets in story cards (ATALM)
  * Make it possible to add PDFs to Story cards (ATALM)
  * Add caption field for videos (ATALM)

* User authentication & permissions
  * Granular user permissions, making it possible to set the restricted stories per username, and allow for private stories created by and only visible to logged in user (ATALM)

### UX/UI

* Public community mode and UI for accessing communities without logging in (ATALM)
* Adding a new feature called a curriculum builder enabling users to create their own story lists (ATALM)
* Color scheme / custom icons for place markers (ATALM)
* Integrate custom error pages into Rails MVC structure (fix logos not working) (post-refactor)
* Improve title tags across the app [760](https://github.com/Terrastories/terrastories/discussions/760) (post-refactor)
* Add "Home Button" image upload to Themes to set your own Nav controls icon
* Mark optional fields as optional in admin UI (post-refactor)
* Add ability to "pin" a story and popup to be the default first to open when loading Terrastories

# Short to Medium Term

### Rails CMS

* Admin settings
  * Allow admin to set the different Filter categories ([more info here](https://docs.google.com/document/d/1FmWs9d-t5bM7RKLnPAeJ6ebMAJeuFXQ23JDXgIWVsEo/edit?usp=sharing))
  * Toggle to set which languages show up for a community (admin ability) [704](https://github.com/Terrastories/terrastories/issues/704)
  * Set which optional fields are shown to a community (admin ability)
  * Set the Terrastories color scheme for a community in Theme [585](https://github.com/Terrastories/terrastories/issues/585)

* Importing & exporting data
  * Add ability to export / backup data and assets via admin UI ([more info here](https://docs.google.com/document/d/1FmWs9d-t5bM7RKLnPAeJ6ebMAJeuFXQ23JDXgIWVsEo/edit?usp=sharing))
  * Import media for online servers (issue to be written / scoped out)
  * Allow rows without media attachment to upload [476](https://github.com/Terrastories/terrastories/issues/476)
  * Ensure that duplicate items cannot be added using the importer [224](https://github.com/Terrastories/terrastories/issues/224)
  * Make errors visible when the importer fails [268](https://github.com/Terrastories/terrastories/issues/268)
  * Add helpful notes about importing CSVs to Speakers and Places views in Administrate [589](https://github.com/Terrastories/terrastories/issues/589)

* User authentication & permissions
  * Permit users to log in / sign up with a username in addition to email [606](https://github.com/Terrastories/terrastories/issues/606)

* Make it possible to add media content hosted elsewhere (ie YouTube, Vimeo) as an embed (issues need to be rewritten)

### UX/UI

* Add full size / enlarged image mode for marker popups & content [350](https://github.com/Terrastories/terrastories/issues/350)
* Add coach marks / overlay for first load of the map [347](https://github.com/Terrastories/terrastories/issues/347)
* Create an introductory panel before displaying the StoryList in Map view [762](https://github.com/Terrastories/terrastories/discussions/762)
* Implementing a new sidebar UI (per this wireframe for [Desktop](https://drive.google.com/file/d/1rYXKAbidpudB-MXoOBceDVJmQ5vSu2ah/view?usp=sharing) and [Mobile](https://drive.google.com/file/d/104FZFtimivx4owGbghW7q-tNWaISCgL8/view?usp=sharing))
* Add visual "seen" cues to show which markers have been opened and which videos played [217](https://github.com/Terrastories/terrastories/issues/217)

### Map

* Add minimap to "Field Kit" (offline) mode [447](https://github.com/Terrastories/terrastories/issues/447)
* Let's implement clustering for points on the map [579](https://github.com/Terrastories/terrastories/issues/579)
* Modify rotate button to allow switching between North and orientation defined by user [169](https://github.com/Terrastories/terrastories/issues/169)
* In addition to storied Place markers, add storied Place polygons to the map ([more info here](https://docs.google.com/document/d/1FmWs9d-t5bM7RKLnPAeJ6ebMAJeuFXQ23JDXgIWVsEo/edit?usp=sharing))

### Back end

* Complete tests coverage ([epic: tests](https://github.com/Terrastories/terrastories/issues?q=is%3Aissue+is%3Aopen+label%3A%22epic%3A+tests%22))

# Long term 

_These are ideas yet to be fully schematized, but a sense of where things are headed. The ideas can be individually scoped for a build-a-thon or seed funding_

* Redesign of Editor/admin back end UX/UI, with more of the core adding/editing functionality taking place directly on the map view (for example, adding points on the map, and editing stories) ([more info here](https://docs.google.com/document/d/1FmWs9d-t5bM7RKLnPAeJ6ebMAJeuFXQ23JDXgIWVsEo/edit?usp=sharing))
* Redesign and streamlining of CSV importer process
* Sharing between Terrastories communities
* Full screen toggle for stories (a view more centered around the stories than the map)
* Toggling between multiple layers / maps
* Ability to set map layers shown per story
* Find a way to display / navigate different places that are associated with a single Story
* Incorporating Mapeo's offline map download script and workflow
* Synchronization between Terrastories instances (such as via p2p), or with a primary cloud instance
* Mobile application version of Terrastories
* "Elder in your pocket" geofencing notifications when you come in proximity to a place and want to hear the story
* Create or decide upon a better FOSS license ([more info here](https://docs.google.com/document/d/1FmWs9d-t5bM7RKLnPAeJ6ebMAJeuFXQ23JDXgIWVsEo/edit?usp=sharing))