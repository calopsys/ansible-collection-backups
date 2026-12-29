# calopsys\.backups Release Notes

**Topics**

- <a href="#v1-0-4">v1\.0\.4</a>
    - <a href="#release-summary">Release Summary</a>
- <a href="#v1-0-3">v1\.0\.3</a>
    - <a href="#breaking-changes">Breaking Changes</a>
- <a href="#v1-0-1">v1\.0\.1</a>
    - <a href="#minor-changes">Minor Changes</a>
    - <a href="#bugfixes">Bugfixes</a>
- <a href="#v1-0-0">v1\.0\.0</a>

<a id="v1-0-4"></a>
## v1\.0\.4

<a id="release-summary"></a>
### Release Summary

Maintenance release\. The roles did not change\. The CI gets the Ansible collections from pinned git commits instead of Ansible Galaxy\.

<a id="v1-0-3"></a>
## v1\.0\.3

<a id="breaking-changes"></a>
### Breaking Changes

* collection \- raised the minimum ansible\-core version to 2\.20\.0\.

<a id="v1-0-1"></a>
## v1\.0\.1

<a id="minor-changes"></a>
### Minor Changes

* restic \- bumped the default restic version to 0\.19\.1\.

<a id="bugfixes"></a>
### Bugfixes

* restic \- fixed the upgrade workflow\. The role now reinstalls restic when the installed version differs from the configured version or when the binary does not run\.
* restic \- removed the temporary download directory even when the installation fails\.

<a id="v1-0-0"></a>
## v1\.0\.0

