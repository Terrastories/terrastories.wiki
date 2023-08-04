Updated on August 4, 2023.

_Please see our [Vision Statement](https://github.com/Terrastories/terrastories/wiki/Vision-Statement) to get a big picture sense of where we're heading as well._

If you are interested in contributing to one of these projects but can't find any relevant issues or don't know where to start, please [get in touch with us](https://github.com/Terrastories/terrastories/wiki/Join-the-conversation!)!

# 2023-2024 Roadmap Goals

### Post-*Explore Terrastories* Refactor

* Introduce new UI from *[Explore Terrastories](https://github.com/Terrastories/explore-terrastories)* into the main Terrastories app
* Following the completion of *Explore Terrastories*, separate React from Rails back end in Terrastories

### Rails CMS

* Data structures
  * Create `Caption` field for media content in Stories and Places models; display in story cards and place marker popups in italics below photos, respectively
  * Create `Links` nested fields for Stories (starting with one, and ability to add more); display as bullets in story cards
  * Make it possible to add PDFs to Story cards [974](https://github.com/Terrastories/terrastories/issues/794)
  * Change `Topic`, `Language`, `Type of Place` field to allow multiple values (tags) instead of just one (post-refactor)
  * Turn these fields along with `Region` into typeahead (post-refactor)
  * Better validations to prevent media files that don't render e.g. 3gp from being uploaded to Story media field (issue to be written)
  * Make it possible to embed basic HTML tags (a, href, strong, em) in `Story` description

* User authentication & permissions
  * Granular user permissions, making it possible to set the restricted stories per username

### UX/UI

* Color scheme / custom icons for place markers [800](https://github.com/Terrastories/terrastories/issues/800)
* Improve title tags across the app [795](https://github.com/Terrastories/terrastories/issues/795)
* Add "Home Button" image upload to Themes to set your own Nav controls icon [811](https://github.com/Terrastories/terrastories/issues/811)
* Add ability to "pin" a story and popup to be the default first to open when loading Terrastories [825](https://github.com/Terrastories/terrastories/issues/825)
* Add ability to sort the order of media attachments to be sorted
* Add ability to sort the order of stories
* Add ability to filter by type of content (see stories with video only, photo only, etc.)
* Adding a new feature called Curriculum Builder enabling users to create their own story lists
* When adding a new Place, ability to remove media attachments once attached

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

* Make it possible to add media content hosted elsewhere (ie YouTube, Vimeo) as an embed (issues need to be rewritten)

### UX/UI

* Add coach marks / overlay for first load of the map [347](https://github.com/Terrastories/terrastories/issues/347)
* Create an introductory panel before displaying the StoryList in Map view [762](https://github.com/Terrastories/terrastories/discussions/762)
* Implementing a new sidebar UI (per this wireframe for [Desktop](https://drive.google.com/file/d/1rYXKAbidpudB-MXoOBceDVJmQ5vSu2ah/view?usp=sharing) and [Mobile](https://drive.google.com/file/d/104FZFtimivx4owGbghW7q-tNWaISCgL8/view?usp=sharing))
* Add visual "seen" cues to show which markers have been opened and which videos played [217](https://github.com/Terrastories/terrastories/issues/217)

### Map

* Add minimap to "Field Kit" (offline) mode [447](https://github.com/Terrastories/terrastories/issues/447)
* Modify rotate button to allow switching between North and orientation defined by user [169](https://github.com/Terrastories/terrastories/issues/169)
* In addition to storied Place markers, add storied Place polygons to the map ([more info here](https://docs.google.com/document/d/1FmWs9d-t5bM7RKLnPAeJ6ebMAJeuFXQ23JDXgIWVsEo/edit?usp=sharing))
* Show different map layers depending on story that is chosen

### Back end

* Complete tests coverage ([epic: tests](https://github.com/Terrastories/terrastories/issues?q=is%3Aissue+is%3Aopen+label%3A%22epic%3A+tests%22))

# Long term 

_These are ideas yet to be fully schematized, but a sense of where we would like to go. The ideas can be individually scoped for a build-a-thon or seed funding_

* Redesign and streamlining of CSV importer process
* Sharing between Terrastories communities
* Timeline toggle
* Full screen toggle for stories (a "Story-first" view more centered around the stories than the map)
* Toggling between multiple layers / maps
* Find a way to display / navigate different places that are associated with a single Story
* Incorporating Mapeo's offline map download script and workflow
* Synchronization between Terrastories instances (such as via p2p), or with a primary cloud instance
* Mobile application version of Terrastories
* "Elder in your pocket" geofencing notifications when you come in proximity to a place and want to hear the story
* [StellarStories](https://github.com/terrastories/stellarstories) - a sister project of Terrastories focused on storytelling about the cosmos
* Create or decide upon a better FOSS license ([more info here](https://docs.google.com/document/d/1FmWs9d-t5bM7RKLnPAeJ6ebMAJeuFXQ23JDXgIWVsEo/edit?usp=sharing))