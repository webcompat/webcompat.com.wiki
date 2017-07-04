placeholder for accomplishments, meetings notes

### Meetings

* chatted with @magsout about #1571. he felt the prototyped solution that allowed for 2nd drag and dropped image made sense over a different prototype that simply prevents a 2nd drag and drop event result. I will go forward in that direction. however would like to note that when a 2nd drag and drop event is handled, this makes the test case scenarios a bit more complex (adds work/time).

* chatted with @miketaylr about #1609. he greenlighted the idea of removing current logic for when you select the description (post #1547) input field, required field validation would get triggered on the previous field (problem/category type). but I will be responsible to double-check that this change doesn't cause unforeseen issues. for ex, will the problem type validation occur otherwise before the user gets to the end of the form?

### Accomplishments

* #1547 got merged
* #613 got closed
* #1574 pushed
* #1609 pushed
* #1571 pushed (may need to be held)
* #1565 (partial fix) pushed

(most goals for the week were completed, although a little late)

### Still working on

* #1565 got postponed (waiting on results from convo with Anthony ? re #1551)
  * but one potential solution was explored
* #1297, looked at but waiting on feedback whether this bug could be closed? https://github.com/webcompat/webcompat.com/issues/1297#issuecomment-311523107

* #1571 
  * also there is a dependency on #1306
  * intend to create a video demo; also document a little pros and cons of approaches of fixing the issue (still not thrilled by the majority voted solution)
~~(got through manual regression tests but think must follow up on an issue with multiple text urls not getting cleared from text area field => verify code fix is in cur branch)~~

* a couple follow ups to #1547 
  ~~* #1574 (mostly coded up but need to update changes post #1547)~~
  * (@miketaylr saw an issue with description placeholder on mobile view; 
  * weird field alignment on small tablet view)

### Miscellaneous (not directly related to webcompat but potentially interesting)

* git shortcuts: https://jonsuh.com/blog/git-command-line-shortcuts/

X-ing out some links b/c in retrospect, I believe for webcompat diagnosis/troubleshooting, the depth of understanding of flexbox needs to be a bit deeper than these links provide
~~* overheard brief chat re flexbox~~
  ~~* one really nice article (quick): http://webdesignerwall.com/tutorials/master-css-flexbox-5-simple-steps~~
  ~~* recent blog post comparing flexbox and css grid (@zoepage requested this topic; it's a high level summary): https://carrotech.wordpress.com/2017/06/19/flexbox-vs-css-grid/~~

