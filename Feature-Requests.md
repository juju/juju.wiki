**Title**|**Description**|**Stakeholder(s)**|**LP Bug**|**Status**
--- | --- | --- | --- | ---
Pre-departure hook | A relation-departed hook cannot be used by a charm to perform cleanup, as the remote service may have already run its relation-departed hook and revoked access.  A pre-departure hook would allow charms the opportunity to clean up properly.| Eco (Stuart Bishop) | [1417874](https://bugs.launchpad.net/juju-core/+bug/1417874) |
image streams for lxc | lxc currently uses ubuntu-cloudimg-query to get images.  It would be nice to be able to specify streams for lxc images | | |