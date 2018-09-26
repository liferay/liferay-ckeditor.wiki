We maintain our own branches/tags (_ee-?.?.x / ee-?.?.?_) for releasing/patching. You'll need to update these branches before building the ZIP file. The ZIP file should only be built against our '_ee-?.?.x_' branches.

* Portal ee-6.1.x & ee-6.0.x are based on CKEditor 3.6.x. Patch on branch _ee-3.6.x_.
* Portal ee-6.2.x has two versions, default (_4.0.x_) and latest (whatever is in [master](https://github.com/liferay/liferay-ckeditor)). Patch on branch _ee-4.0.x_.
    * Latest (_master_ can be used by setting _editor.ckeditor.version_, from default to latest, in your _portal-ext.properties- file.
    * If the fix is in Portal and effects CKEditor in master, it likely needs to be backported to ee-6.2.x ckeditor_latest_diff.
* Portal master is based on CKEditor [master](https://github.com/liferay/liferay-ckeditor). Patch on corresponding CKEditor _ee-?.?.x_ branch.
    * Releases from CKSource, CKEditor's author, should be priority, then if patching is still needed, we patch on top of those releases. We should be trying to use the most recent, compatible, CKEditor release rather than patching.
* Cherry-pick, if possible, rather than manual patching.

1. Update, modify, commit
```
$ git checkout ee-?.?.x
[... cherry-pick, commit, etc.]
```

**IMPORTANT:** Commit messages must follow these patterns or they will be rejected.
* For backporting an original CKEditor commit.

```
LPS-1234 Original CKEditor commit message.
http://dev.ckeditor.com/ticket/5678
```

* For your own custom commits.

```
LPS-1234 Your own descriptive message.
```

2. Version and Change Log
* **For 3.6.x:** Update and commit the version/revision numbers in __dev/releaser/release.sh_, _release.bat_.

Example: https://github.com/liferay/liferay-ckeditor/commit/2b71803e858ddfc4150f4b331aa1b9a433734faa

* **For 4.x:** 
    * If necessary, update and commit CKBuilder version numbers in _dev/builder/build.sh_. Example: https://github.com/liferay/liferay-ckeditor/commit/900177cf3db8bee46563be9958d5f4eff50f3ea8
    * Update and commit CKEditor version/revision numbers in _dev/builder/build.sh_, and _CHANGES.md_. Example: https://github.com/liferay/liferay-ckeditor/commit/ceaa046339ed1b661c4863ef5039dbfee1cda4ae

_CHANGES.md_

Please format entries as:
```
* [#LPS-56987](https://issues.liferay.com/browse/LPS-56987): Backport [#10042](https://dev.ckeditor.com/ticket/10042): Allow setting meaningful title for inline editable element
* [#LPS-56357](https://issues.liferay.com/browse/LPS-56357): Text Area not working properly during resizing of dialog window.
```

3. Send Pull Request to repository owner (everyone else)


**IMPORTANT:** Be sure you have tested the new CKEditor ZIP in Portal before sending to repository owner.  **Do not commit ZIP to Portal**.

```
$ git pr -u <REPO_OWNERS_GITHUB_ID> -b ee-?.?.x submit "<JIRA_ID>"
```