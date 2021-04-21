## Goals and so far realized features

**The aim is to provide a simple, searchable photo archive gallery system**. The photo
  documentation should be essential, like also support for showing photos in prepared
  albums as well as pictures selected for occasional purposes.
  It should be available for any computer (Windows, Mac, Linux) with any modern
  web browser; from a server, a cloud, or locally, as soon as required support 
  software could be made available (including Nodejs, SQLite and some others).

**The GUI is meant to be self-explaining** and intuitive, with an image
  'content menu'. The user is encouraged to observe 'tool tip' texts.
  There is an image temporary-marking tool, and the thumbnails are
  draggable into desired order, which may be saved.**\***
  There are no manuals except ` ? ` buttons. The ESC key has generally
  a "close window", "go back", or "leave" meaning. Have a try (in Swedish) at [mish.hopto.org](https://mish.hopto.org/)!

**Image descriptions** are contained in the metadata of the original image
  (exception: GIFs). This means that any image collection (directory/folder/
  album) may be "dis-structured" without loss of information regarding
  any individual image, except their sequencing and hide status in the
  directory/album. The description texts may be immediately updated when
  the pictures are viewed, and any image may be shown in several albums through
  links, managed by the user's GUI.**\*** All texts and file names will be freely
  searchable over albums.

**Image albums**, directories distuingished by an empty indicator file named
  `.imdb`, are leafs in directory trees with image files. Albums may be
  pre-populated or filled by image uploads, managed by the GUI.*
  _Each image album_ contains its own auto-generated list of image names,
  called `_imdb_order.txt`, with the desired image show order, and other
  'show-time properties', such as hide/show settings.

**Image names** (file names without extensions) must be unique within an
  album, for example, `namex.png` and `namex.jpg` may not co-exist (NOTE:
  still not entirely automatically prohibited). _File names_ may not
  contain spaces (so far).

**Thumbnail and slideshow images** are automatically regenerated
  when needed (example: when the original image is updated/edited; the
  changes will be instantly visible in spite of browser caching)
  _They live in the same directory_ as their originals as (fake) PNG files
  prefixed with `_mini_` and  `_show_`, respectively. Actually, real PNGs may
  be rare, most are probably JPEGs. For example, a TIFF image has a JPEG
  thumbnail appearing as fake PNG. Most common image formats are accepted.
  Also GIF images can be shown as thumbnail/slideshow fake "PNG GIF"s;
  in this case, however, without any metadata.

**The screen layout should be ready for wall projection** to any meeting.
  At show time, the slide show may be run entirely from a keyboard,
  supplemented by mouse pointing (the cursor appearance should neatly
  permit useful pointing when needed). Legends (text descriptions)
  appear below the pictures.


***
**\*** There is a user login system where the user's credentials tells what
  is allowed regarding permanent modifications of albums and pictures.
  Anyone is by default logged in as user **guest**; must be qualified by the gallery
  administrator to be allowed to log in otherwise, in order to get more permissions
  than just to view pictures and reorder them temporarily (click the category
  label, e.g. `[guest]`, to get an overview).

