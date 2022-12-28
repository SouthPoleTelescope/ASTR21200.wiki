
#  Stone Edge Observatory (SEO)

This is THE main telescope you will use in this course. Information on the telescope is at
[Stone Edge Observatory](https://sites.google.com/a/starsatyerkes.net/yerkesprojects/tools/telescope-upgrades/stone-edge-observatory): 

This page has links to all public pages including links to telescope information, data access and tutorials. You can find many of these links directly on the [Stars Server](https://stars.uchicago.edu/).

Additional information on the SEO CCD camera can be found on the sub-page [SEO Proline PL230 camera](https://wiki.uchicago.edu/display/2HA/SEO+Proline+PL230+camera).

Additional information on the SEO CMOS camera can be found on the sub-page [SEO SBIG CMOS camera](https://wiki.uchicago.edu/display/2HA/SEO+SBIG+CMOS+camera).

## SEO Observing Calendar

To add the SEO calendar to your own calendar, use this link! https://calendar.google.com/calendar/u/0/r?cid=vembf65n57a0k0a2iqe7k453lo@group.calendar.google.com

## Downloading Data from SEO

Most of the data is on the [Stars Server](https://stars.uchicago.edu/). Information on the file organization on the stars server is on the Project page under [Guide to the Stars Server](https://sites.google.com/a/starsatyerkes.net/yerkesprojects/tools/campus-server/guide-to-the-stars-server).


### Access to data from Unix terminal
You have FTP and WGET access to STARS. You can find details on using this interface at [Guide to the Stars Server -> Remote Access / File Transfer](https://sites.google.com/a/starsatyerkes.net/yerkesprojects/tools/campus-server/guide-to-the-stars-server). See information below where on the server to find the data.

### Access through FTP Clients
You can use [Cyberduck](https://cyberduck.io/download/) (Mac) or [WinSCP](https://winscp.net/eng/index.php) (Windows) to access the files via FTP. It's anonymous loging and you can only download files, not upload files to Stars.

### Access through STARS FITS Viewer / Direct Download

Various options: 
* Access FITS Viewer at: https://stars.uchicago.edu/
* Access the raw folder structure at: http://stars.uchicago.edu/images/
* Download entire folders:
  * Use WGET as described in [Guide to the Stars Server -> Remote Access / File Transfer](https://sites.google.com/a/starsatyerkes.net/yerkesprojects/tools/campus-server/guide-to-the-stars-server).
  * From python use [SEO UChicago > Pipeline > DataDownload.ipynb](https://drive.google.com/file/d/1PXDaOjAe5TLqUqrWNtlWcVNzUQEIS78s/view?usp=sharing): Open the ipynp with google colab or download it to your computer and run it there.

Look at the [Guide to the Stars Server](https://sites.google.com/a/starsatyerkes.net/yerkesprojects/tools/campus-server/guide-to-the-stars-server) for more information on STARS and the FITS Viewer.

### SEO Telescope Data

The Stoneedge Observatory telescope data is available:
* For live observations
* * On the FITS viewer under [stars.uchicago.edu/fitsview22](http://stars.uchicago.edu/fitsview22) . There is a FITS viewer for each year for which there's data
* * As raw and reduced files under [stars.uchicago.edu/images/StoneEdge/0.5meter](http://stars.uchicago.edu/images/StoneEdge/0.5meter/)
* * If you log in (see information above) under /data/images/StoneEdge/0.5meter/Year/Date/Observation/File.fits

* For Queue observations
 * * On the FITS viewer under [stars.uchicago.edu/queue](http://stars.uchicago.edu/queue)
 * * As raw files under [stars.uchicago.edu/images/queue](http://stars.uchicago.edu/images/queue/)
 * * If you log in (see information above) under /data/images/queue/username/observation/File.fits