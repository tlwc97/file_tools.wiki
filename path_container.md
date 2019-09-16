# path_container


***


### Path
> _class_

Takes a file path argument and parses it to instance attributes dir, name and ext. The Path property returns the full path  using dir, name and ext. The File property returns a file using name and ext. Assigning a value to Path updates dir, name and ext. Assigning a value to File updates name and ext.

`x = Path(path)`

***

`# changes x.name and x.ext but not x.dir`

`x.File = new_file`

`# changes x.dir, x.name and x.ext`

`x.Path = new_path`

`# x.dir, x.name and x.ext have no special behavior, but changing them changes the return values of Path and File`

`## changing x.dir will not alter the return value of File`
