**Here is a list of packages**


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

You download packages into

>..Packages\Compressed

and extract them into

>..Packages\Extracted

then copy and paste extracted package to

>D:\Github\Visual-Studio-gtkmm\projects\

The point is that "..Packages\Extracted" won't be modified, while packages in "..projects" directory
might be modified, so you'll always have a fresh copy of extracted package if needed.
At least disk space should not be an issue?

Each solution contains at least one readme file, each of these readme files has the same
name and version as the actual package needed to build solution.

You need to read latest version readme file, there is everything you need including download link
to the official webpage containg the package.

Here is full list with download links, containing both optional
and required packages.

These links are also available within solutions, inside readme
files, so you can either download all of them now, or download one by one
as you progress trough dependecy tree.

download into:

>D:\Github\Visual-Studio-gtkmm\Packages\Compressed


**Step 2**

Package | Version | Homepage
------- | ------- | --------
atk | 2.18.0 | [atk](http://ftp.gnome.org/pub/GNOME/sources/atk/)

atkmm | 2.24.1 | [atkmm](http://ftp.gnome.org/pub/GNOME/sources/atkmm/)

boost | 1.59.0 | [boost](http://www.boost.org/)

bzip2 | 1.0.6 | [bzip2](http://www.bzip.org/)

cairo | 1.14.4 | [cairo](http://cairographics.org/releases/)

cairomm | 1.12.0 | [cairomm](http://cairographics.org/releases/)

adwaita-icon-theme | 3.18.0 | [adwaita-icons-theme](http://ftp.gnome.org/pub/GNOME/sources/adwaita-icon-theme/)

hicolor-icon-theme | 0.15 | [hicolor-icons-theme](http://freedesktop.org/wiki/Software/icon-theme/)

crypto++ | 5.6.2 | [crypto++](https://www.cryptopp.com/)

dirent | 1.21 | [dirent](http://softagalleria.net/dirent.php)

expat | 2.1.0 | [expat](http://expat.sourceforge.net/)

fontconfig | 2.11.94 | [fontconfig](http://www.freedesktop.org/software/fontconfig/release/)

freeglut | 3.0.0 | [freeglut](http://freeglut.sourceforge.net/)

freetype | 2.5.5 | [freetype](http://freetype.org/download.html)

gdk-pixbuf | 2.32.2 | [gdk-pixbuf](http://ftp.acc.umu.se/pub/GNOME/sources/gdk-pixbuf/)

gettext | 0.19.6 | [gettext](ftp://ftp.gnu.org/pub/gnu/gettext/)

glib | 2.46.2 | [glib](http://ftp.acc.umu.se/pub/GNOME/sources/glib/)

glibmm | 2.46.1 | [glibmm](http://ftp.acc.umu.se/pub/GNOME/sources/glibmm/)

goocanvas | 2.0.2 | [goocanvas](http://ftp.acc.umu.se/pub/GNOME/sources/goocanvas/)

goocanvasmm | 1.90.9 | [goocanvasmm](http://ftp.acc.umu.se/pub/GNOME/sources/goocanvasmm/)

gstreamer | 1.4.4 | [gstreamer](http://ftp.acc.umu.se/pub/GNOME/sources/gstreamer/)

gstreamermm | 1.4.3 [gstreamermm](http://ftp.acc.umu.se/pub/GNOME/sources/gstreamermm/)

gtk+ | 3.16.7 | [gtk+](http://ftp.acc.umu.se/pub/GNOME/sources/gtk+/)

gtkmm | 3.16.0 | [gtkmm](http://ftp.acc.umu.se/pub/GNOME/sources/gtkmm/)

harfbuzz | 1.0.6 | [harbuzz](http://www.freedesktop.org/wiki/Software/HarfBuzz/)

icu | 56.1 | [icu](http://site.icu-project.org/download)

jasper | 1.900.1 | [jasper](https://www.ece.uvic.ca/~frodo/jasper/)

jbigkit | 2.1 | [jbigkit](https://www.cl.cam.ac.uk/~mgk25/jbigkit/)

libepoxy | 1.3.1 | [libepoxy](https://github.com/Nephatrine/libepoxy)

libffi | 3.1. | [libffi](https://sourceware.org/libffi/)

libiconv | 1.14 | [libiconv](http://ftp.gnu.org/gnu/libiconv/)

libjpeg-turbo | 1.4.2 | [libjpeg-turbo](http://libjpeg-turbo.virtualgl.org/)

libpng | 1.6.18 | [libpng](http://www.libpng.org/pub/png/libpng.html)

libsigc++ | 2.5.4 | [libsigc++](http://libsigc.sourceforge.net/)

libxml2 | 2.9.3 | [libxml2](http://www.xmlsoft.org/)

pango | 1.36.8 | [pango](http://ftp.acc.umu.se/pub/GNOME/sources/pango/)

pangomm | 2.38.1 | [pangomm](http://ftp.acc.umu.se/pub/GNOME/sources/pangomm/)

pcre | 8.37 | [pcre](http://www.pcre.org/)

pcre2 | 10.20 | [pcre2](http://www.pcre.org/)

pixman | 0.32.8 | [pixman](http://cairographics.org/releases/)

pkg-config | 0.29 | [pkg-config](http://pkgconfig.freedesktop.org/releases/)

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

This is yet another reason why we created folder

>D:\Github\Visual-Studio-gtkmm\projects\Extracted

After extraction you can check that contents are extracted correctly.
If you do something wrong likely errors are "can't find source file"

Once done copy extracted package into projects directory, which will merge
extracted folder containing sources with solutions in projects directory.

There is no possibility to override anything since projects and solutions are
all put into msvc-140 folder, only exception is ICU package, therefore safer
option is to no override anything.
