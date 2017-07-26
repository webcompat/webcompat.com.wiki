purpose: asking questions about the scope and expectations for webcompat.com Image Editor feature; the goal is to get the boundaries necessary to flesh out the user flow and wireframes (start thinking about tech considerations)

---

### questions 072617 am

* at what point in the flow do you expect image editing to happen?
  * only before the initial issue is saved?
  * also after the issue has been created? (after issue has been saved, user can upload additional images, do these need an editor feature?)

* is canvas the only/best option? is it possible to use svg for this? would there be any benefits?

* do you need to keep a copy of the original image? (with edits as an overlay) or is the expectation to save annotations as changes to the original image (saving only one file)

* how frequently should the image get saved (ie before the file upload)?
  * if it should get saved before file upload 
    * where should it get saved (before the file upload happens on form submit)? in browser storage?

* do you need to support things like undo/redo (how many steps)

* do you want the image to be editable in a separate tab/window/popup (the default image size looks a bit small)

* is there any flexibility in requirements to extend features to include choosing colors (other than yellow/black)? (maybe a color picker something similar to choosing label colors in github)
  * arguments for
    * yellow might not always provide enough contrast against the website background/section
    * gives people a sense of choice/freedom
    * potentially makes people happy (if reporters are generally super techy maybe this feature is more neutral)
  * arguments against
    * potentially adds another couple steps to the user flow

* is it expected to extend the features of the editor in the future or do you expect it would only ever have the 2-3 current features
