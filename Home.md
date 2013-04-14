This image database is built from metadata embedded in photo and video files. [Metadata](http://en.wikipedia.org/wiki/Metadata) are information stored into a file about the file itself. In this case we store information about the species, stage of life, habitat, etc... of the organism shown or even geolocation data and the city where the photo was taken.

Metadata is written to files with an editor, a desktop app developed for this project and named **Véliger**. The files are read by a robot, called **Cifonauta**, that extracts metadata information and upload or update images on this website.

## Véliger

**Véliger** metadata editor was developed in [Python](http://www.python.org/) with a [Qt](http://qt.nokia.com/) user interface. You can add/edit metadata from photos and videos, including geolocation (via GoogleMaps) and related bibliographic references (via MendeleyAPI). Below is a recent screenshot of the program interface:  
![Véliger - Editor de Metadados](http://cifonauta.cebimar.usp.br/static/img/veliger2011_thumb.jpg)

## Cifonauta

**Cifonauta** manager robot is a [Python](http://www.python.org/) script that detects new images and modified files, extracts metadata and updates our database.

## Website

Website application and interface is built with [Django](http://www.djangoproject.com/) framework and a [PostgreSQL](http://www.postgresql.org/) database.

## Programs and third party libraries

### Main

- [Python](http://www.python.org/)
- [Django](http://www.djangoproject.com/)
- [PostgreSQL](http://www.postgresql.org/)
- [Qt](http://qt.nokia.com/)
- [FFmpeg](http://www.ffmpeg.org/)
- [ImageMagick](http://www.imagemagick.org/)

### Python libs

- [IPTCInfo](https://bitbucket.org/gthomas/iptcinfo/)
- [pyexiv2](http://tilloy.net/dev/pyexiv2/)
- [Psycopg](http://initd.org/psycopg/)
- [python-oauth2](https://github.com/simplegeo/python-oauth2/)
- [python-suds](https://fedorahosted.org/suds/)
- [PyQt](http://www.riverbankcomputing.co.uk/software/pyqt/)
- [Fabric](http://fabfile.org/)

### Django packages

- [django-articles](https://github.com/codekoala/django-articles/)
- [django-mptt](https://github.com/django-mptt/django-mptt/)
- [django-rosetta](http://code.google.com/p/django-rosetta/)
- [django-datatrans](https://github.com/citylive/django-datatrans/)
- [django-debug-toolbar](https://github.com/robhudson/django-debug-toolbar/)
- [South](http://south.aeracode.org/)
- [sorl-thumbnail](https://github.com/sorl/sorl-thumbnail)
- [johnny-cache](http://packages.python.org/johnny-cache/)
- [dajaxice/dajax](http://www.dajaxproject.com/)

### Server

- [Apache](http://www.apache.org/)
- [Nginx](http://wiki.nginx.org/)
- [Memcached](http://memcached.org/)

### Web services
- [ITIS](http://www.itis.gov/)
- [Mendeley API](http://dev.mendeley.com/)

### HTML, CSS e JavaScript

- [jQuery](http://jquery.com/)
- [Blueprint](http://www.blueprintcss.org/)
- [VideoJS](http://videojs.com/)
- [HTML5 Boilerplate](http://html5boilerplate.com/)
- [Highslide JS](http://highslide.com/)
- [Slides](http://slidesjs.com/)
- [Treeview](http://bassistance.de/jquery-plugins/jquery-plugin-treeview/)