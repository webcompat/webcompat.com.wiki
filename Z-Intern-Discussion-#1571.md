placeholder: debate about pros/cons of 2 approaches of handling #1571 (request to add ability to support multiple image drag and drop - dnd - events)

high level: 2 approaches were explored
* most conservative approach: prevents a 2nd drag and drop event (previously when you dragged a second image over a filled file input field, the browser url would update and replace the webcompat.com site with the 2nd image file  ) ... (local branch issues/1571/4)
  * this approach blocks a response to the 2nd drag and drop event where the first image can only be replaced by  clicking on the Remove file button
  * this approach addresses the user pain of having to click the back button to return to the webcompat.com site (from file uri change)

* less conservative approach: allows a 2nd drag and drop event which replaces an existing image in the file input field. (local branch issues/1571/1c)
  * this approach mucks slightly with the file input state (now it can simultaneously be in 2 states, able to accept new files and able to remove an existing file); this will be potentially confusing to current users
  * but this approach does allow the requested change: now a user can drag and drop a 2nd image over a filled file input field
    * the input field will be updated
    * the text url in the text area field gets updated for the 2nd dragged image

my favored solution would be the first because
  * it keeps the file input states a bit cleaner and binary (less confusing user experience)
  * it still addresses the pain point of having the return to a webcompat.com site (after redirecting to 2nd file uri in the browser)