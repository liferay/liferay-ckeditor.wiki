1. **Copy the new ZIP files (CKEditor, WSC, SCAYT)** to `portal-web\third-party`

**Note:** Because CKEditor plugins may be version dependent, you may also need to download and update the [ WebSpellChecker (WSC)](https://ckeditor.com/cke4/addon/wsc) and [SpellCheckAsYouType (SCAYT)](https://ckeditor.com/cke4/addon/scayt) plugins.

2. Edit _portal-web/build.xml_ (_Liferay Portal 6.2 & 6.1 & 6.0 only_):
```
<property name="ckeditor.file" value="ckeditor_<VERSION>.zip" />
<property name="scayt.file" value="ckeditor_<VERSION>.zip" />
<property name="wsc.file" value="ckeditor_<VERSION>.zip" />
```

3. Delete (_Liferay Portal 6.0.x & 6.1.x only_): 
```
portal-web/docroot/html/js/editor/ckeditor_diffs/ckeditor.js
portal-web/docroot/html/js/editor/ckeditor/
```

4. Build CKEditor in Portal

**For 6.0.x, 6.1.x, 6.2.x:**
```
$ cd portal-web/
$ ant build-ckeditor
```

**For 7.0.x:**
```
$ cd modules/frontend/frontend-editors-web/
$ ant clean deploy
```

5. Commit files to Portal (_repository owner only_)

**Be sure NOT to commit the uncompressed development version.**
```
$ cd ..     # portal root
$ git add . # ckeditor.js, build.xml, ckeditor_?.?.?.zip, wsc_?.?.?.zip, scayt_?.?.?.zip, ckbuilder.jar, versions.xml, versions.html, etc. 
$ git commit -m "<JIRA-ID> Updating CKEditor to <GIT-TAG>" # 6.0.x & 6.1.x only
$ unzip -z portal-web/third-party/ckeditor_?.?.?.zip
  SHA: xxxxxxx
$ git commit -m "<JIRA-ID> Updating CKEditor to <SHA-FROM-ZIP-COMMENT>"
```
6. Send changes for further review to be pushed upstream (_repository owner only_)