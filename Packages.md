**Here is a list of packages**

**UPDATE:**
You are not required to follow this page and download packages manaully, since there is a master solution
with project that automatically downloads, extracts and set's up all you need within Visual
studio such as configuring with GNU autotools and installing stuff.

Use following information in case if 'master' solution does not do the job as expected.

**Step 1**

Now we have all but the actual code which to compile, (we'll call them packages from now on)
Each package has it's version number, and it's important you compile only those
package versions for which the projects has been configured!

While visiting official websites providing these packages you might see that there is a
newer version of package available, but please refrain from downloading package versions
other than mentioned to avoid frustration.

Some newer version packages simply either do not work or require to much "hacking".

I'm updating projects every few weeks or month's to compile latest available sources.

There will be a lot of packages to download, that's why we created a folder

>D:\Github\Visual-Studio-gtkmm\Packages\

Each solution contains at least one readme file, each of these readme files has the same
name and version as the actual package needed to build solution.

You need to read latest version readme file, there is everything you need including download link
to the official webpage containg the package.

Here is full list with download links, containing both optional
and required packages.

These links are also available within solutions, inside readme files.

Just in case if master solution won't works as expected you can use this list to
download packages manually...

download into:

>D:\Github\Visual-Studio-gtkmm\Packages\Compressed


**Step 2**

Package | Version | Homepage
------- | ------- | --------
atk | 2.20.0 | [atk](http://ftp.gnome.org/pub/GNOME/sources/atk/)
atkmm | 2.24.2 | [atkmm](http://ftp.gnome.org/pub/GNOME/sources/atkmm/)
boost | 1.61.0 | [boost](http://www.boost.org/)
bzip2 | 1.0.6 | [bzip2](http://www.bzip.org/)
cairo | 1.15.2 | [cairo](http://cairographics.org/releases/)
cairomm | 1.12.0 | [cairomm](http://cairographics.org/releases/)
adwaita-icon-theme | 3.20.0 | [adwaita-icons-theme](http://ftp.gnome.org/pub/GNOME/sources/adwaita-icon-theme/)
hicolor-icon-theme | 0.15 | [hicolor-icons-theme](http://freedesktop.org/wiki/Software/icon-theme/)
crypto++ | 5.6.3 | [crypto++](https://www.cryptopp.com/)
dirent | 1.21 | [dirent](http://softagalleria.net/dirent.php)
expat | 2.2.0 | [expat](http://expat.sourceforge.net/)
fontconfig | 2.11.94 | [fontconfig](http://www.freedesktop.org/software/fontconfig/release/)
freeglut | 3.0.0 | [freeglut](http://freeglut.sourceforge.net/)
freetype | 2.6.3 | [freetype](http://freetype.org/download.html)
gdk-pixbuf | 2.34.0 | [gdk-pixbuf](http://ftp.acc.umu.se/pub/GNOME/sources/gdk-pixbuf/)
gettext | 0.19.8 | [gettext](ftp://ftp.gnu.org/pub/gnu/gettext/)
glib | 2.48.1 | [glib](http://ftp.acc.umu.se/pub/GNOME/sources/glib/)
glibmm | 2.46.2 | [glibmm](http://ftp.acc.umu.se/pub/GNOME/sources/glibmm/)
goocanvas | 2.0.2 | [goocanvas](http://ftp.acc.umu.se/pub/GNOME/sources/goocanvas/)
goocanvasmm | 1.90.9 | [goocanvasmm](http://ftp.acc.umu.se/pub/GNOME/sources/goocanvasmm/)
gstreamer | 1.4.4 | [gstreamer](http://ftp.acc.umu.se/pub/GNOME/sources/gstreamer/)
gstreamermm | 1.4.3 | [gstreamermm](http://ftp.acc.umu.se/pub/GNOME/sources/gstreamermm/)
gtk+ | 3.16.7 | [gtk+](http://ftp.acc.umu.se/pub/GNOME/sources/gtk+/)
gtkmm | 3.16.0 | [gtkmm](http://ftp.acc.umu.se/pub/GNOME/sources/gtkmm/)
harfbuzz | 1.2.7 | [harbuzz](http://www.freedesktop.org/wiki/Software/HarfBuzz/)
icu | 56.1 | [icu](http://site.icu-project.org/download)
jasper | 1.900.1 | [jasper](https://www.ece.uvic.ca/~frodo/jasper/)
jbigkit | 2.1 | [jbigkit](https://www.cl.cam.ac.uk/~mgk25/jbigkit/)
libepoxy | 1.3.1 | [libepoxy](https://github.com/Nephatrine/libepoxy)
libffi | 3.1 | [libffi](https://sourceware.org/libffi/)
libiconv | 1.14 | [libiconv](http://ftp.gnu.org/gnu/libiconv/)
libjpeg-turbo | 1.5.0 | [libjpeg-turbo](http://libjpeg-turbo.virtualgl.org/)
libpng | 1.6.23 | [libpng](http://www.libpng.org/pub/png/libpng.html)
libsigc++ | 2.6.2 | [libsigc++](http://libsigc.sourceforge.net/)
libxml2 | 2.9.4 | [libxml2](http://www.xmlsoft.org/)
pango | 1.40.0 | [pango](http://ftp.acc.umu.se/pub/GNOME/sources/pango/)
pangomm | 2.40.0 | [pangomm](http://ftp.acc.umu.se/pub/GNOME/sources/pangomm/)
pcre | 8.39 | [pcre](http://www.pcre.org/)
pcre2 | 10.21 | [pcre2](http://www.pcre.org/)
pixman | 0.34.0 | [pixman](http://cairographics.org/releases/)
pkg-config | 0.29.1 | [pkg-config](http://pkgconfig.freedesktop.org/releases/)
readline | 5.0.1 | [readline](https://cnswww.cns.cwru.edu/php/chet/readline/rltop.html)
tiff | 4.0.6 | [tiff](http://www.remotesensing.org/libtiff/)
wineditline | 2.101 | [wineditline](http://mingweditline.sourceforge.net/)
liblzma | 5.2.2 | [liblzma](http://tukaani.org/xz/)
zlib | 1.2.8 | [zlib](http://www.zlib.net/)


**Step 3**

Once downloaded it's best to extract them all, but note that bulk extraction
might yield bad results, instead you'll need to open one by one, check the order
of folders and then extract one by one.

Some packages are compressed into "root" folder containing version number,
while others are compressed either without "root" folder or without version
number, so you need to ensure that correct contents are extracted into
folder name that is identical to folder name present in

>D:\Github\Visual-Studio-gtkmm\projects\

After extraction you can check that contents are extracted correctly.
If you do something wrong likely errors are "can't find source file"

There is no possibility to override anything since projects and solutions are
all put into msvc-140 folder, the only exception is ICU package, therefore safer
option is to no override anything.
