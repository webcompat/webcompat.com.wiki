placeholder for accomplishments, meetings notes

### Meetings

* chatted with @magsout about #1571. he felt the prototyped solution that allowed for 2nd drag and dropped image made sense over a different prototype that simply prevents a 2nd drag and drop event result. I will go forward in that direction. however would like to note that when a 2nd drag and drop event is handled, this makes the test case scenarios a bit more complex (adds work/time).

* chatted with @miketaylr about #1609. he greenlighted the idea of removing current logic for when you select the description (post #1547) input field, required field validation would get triggered on the previous field (problem/category type). but I will be responsible to double-check that this change doesn't cause unforeseen issues. for ex, will the problem type validation occur otherwise before the user gets to the end of the form?

### Accomplishments

* #1547 got merged
* #613 got closed

### Still working on

* #1565 got postponed (waiting on results from convo with Anthony ? re #1551)
  * but one potential solution was explored
* #1297, looked at but waiting on feedback whether this bug could be closed? https://github.com/webcompat/webcompat.com/issues/1297#issuecomment-311523107
* #1571 (got through manual regression tests but think must follow up on an issue with multiple text urls not getting cleared from text area field => verify code fix is in cur branch)
* a couple follow ups to #1547 
  * #1574 (mostly coded up but need to update changes post #1547)
  * (@miketaylr saw an issue with description placeholder on mobile view; 
  * weird field alignment on small tablet view)

### Miscellaneous (not directly related to webcompat but potentially interesting)

* overheard brief chat re flexbox
  * one really nice article (quick): http://webdesignerwall.com/tutorials/master-css-flexbox-5-simple-steps
  * recent blog post comparing flexbox and css grid (@zoepage requested this topic; it's a high level summary): https://carrotech.wordpress.com/2017/06/19/flexbox-vs-css-grid/

* had a nice Q&A with @magsout re what are good use cases for using redux. this is a summary:
  * can be helpful to store state in redux when wanting to pass the same data down through many levels of components (ie 5+ levels)
  * generally use redux when the app makes api calls
  * when unrelated components need to access the same state (ie components do not share any parent-child or relative relationship)
  * storing session authentication status could be good for redux but on the other hand some data that could be stored in redux could alternatively be stored in places like local storage, indexed db, cookies...

* git shortcuts: https://jonsuh.com/blog/git-command-line-shortcuts/

