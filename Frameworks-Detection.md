Since 2019, we added the possibility to automatically detect some framework.

We currently detect

* FastClick (dec 2018 ~ firefox 67)
* Marfeel (june 2019 ~ firefox 69)
* Mobify (june 2019 ~ firefox 69)


## Process for adding a new framework

1. Open an issue on webcompat.com
2. Add the label on the list of labels
3. Add the label in the authorized extra_labels in webcompat.com source code.
4. Modify the addon reporter to make it able to detect the targeted framework. 