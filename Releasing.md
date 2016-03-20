## Rules for Releases
* **Links to unfinished pages should redirect to construction.php instead.**
* **Pages should be mostly finished.** It is ok to release unfinished pages if you want feedback for them, but be aware that the public will be able to see it.

## Version Naming Scheme

The scheme is: `<year>-<month>-<number>`

`<number>` is the number of the release for that month. e.g., the second release in March 2016 would be 2016-3-2.

## How to Release

1. Create a release on github.com
  1. Go [here](https://github.com/jdreddaway/gtsailing-website/releases/new) to create a new release.
  1. Fill out the information, using an appropriate version name as described above.
  1. Click "publish release".
1. Put the source code onto the server.
  1. Use the credentials on the Google Drive or on the Sailing Club's TSquare site to sftp into ftp.gtsailing.org
  1. Copy the updated source code to the server. I suggest using something like Beyond Compare.
  1. Make sure that you do not accidentally change `/includes/common/settings.php`.
1. **Make sure everything looks good on [gtsailing.org](http://gtsailing.org)!**