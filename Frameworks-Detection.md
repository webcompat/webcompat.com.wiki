Since 2019, we added the possibility to automatically detect some framework.

We currently detect

* FastClick (dec 2018 ~ firefox 67)
* Marfeel (june 2019 ~ firefox 69)
* Mobify (june 2019 ~ firefox 69)


## Process for adding a new framework

1. Open an [issue on webcompat.com](https://github.com/webcompat/webcompat.com/issues/new)
2. Add the [label on the list of labels](https://github.com/webcompat/web-bugs/labels)
3. Add the label in the [authorized extra_labels in webcompat.com source code](https://github.com/webcompat/webcompat.com/blob/b19a963b206f032469119b2d3703762ac9d16adc/config/__init__.py#L185-L198).
4. Open [an issue in Bugzilla](https://bugzilla.mozilla.org/enter_bug.cgi?product=Web%20Compatibility&component=Tooling%20%26%20Investigations) for modifying the reporter addon.
5. Modify the reporter addon to make it able to detect the targeted framework. For example see what has been done for [marfeel and mobify](https://phabricator.services.mozilla.com/D33018)