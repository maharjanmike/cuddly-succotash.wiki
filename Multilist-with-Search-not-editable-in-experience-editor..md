Recently, i faced the same issue as posted here in stack overflow.
> http://stackoverflow.com/questions/36981133/how-to-use-editframe-to-edit-multilist-field-with-search

To fix this issue,navigate to
> `\Website\sitecore\shell\Controls\BucketList`

Open BucketList.js file

Comment the following line.
> `self.contentLanguage = $('scLanguage').value;`


Add the following line.
> ` self.contentLanguage = $('ContentEditorForm').lang;`



