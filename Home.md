## Goals and so far realized features

**This system should be available** for any computer (Windows, Mac, Linux) with 
  any modern web browser; from a server, a cloud, or locally, when required support 
  software is available (including Nodejs, SQLite and a some others)

**Common image formats** should be accepted, TIFF included. Also GIF 
  images can be shown using fake-named 'PNG GIFs' as thumbnail/slideshow 
  images, though, of course, without any metadata.

**Image descriptions** are contained in the metadata of the original image
  (exception: GIFs). All texts and file names will be freely searchable
  over albums. This means that any image collection (directory/folder/
  album) may be "dis-structured" without loss of information regarding
  any idividual image, except their sequencing and hide status in the
  directory/album.

**Thumbnail and slideshow images** are automatically regenerated
  when needed (example: when the original image is updated/edited; the
  changes will be instantly visible in spite of browser caching)
  They live in the same directory as their originals as (fake) PNG files
  prefixed with _mini_ and  _show_, respectively. Actually, real PNGs may
  be rare, most are probably JPEGs. For example, a TIFF image has a JPEG
  thumbnail appearing as fake PNG.
