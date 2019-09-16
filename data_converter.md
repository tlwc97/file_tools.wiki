## data_converter

***

### df(path, df=None)

> function

`path -> file path`

`df -> pandas.DataFrame`

`If df is None, path is read into a pandas.DataFrame and returned. Otherwise, df is written to path and path is returned. Supported file types are csv, xlsx, json and html.`

### string(path, string=None)

> function

`path -> file path`

`string -> str object`

`If string is None, path is read into a str and returned. Otherwise, str is written to path and path is returned. Supported file types are txt, sql, py and html`

### file(src, dest)

> function

`src -> path representing the file to be read`

`dest -> path representing the file to be written`

`If src is an html file and dest is a txt file, or vice versa, string is used to read src and write dest. Otherwise df() is used to read src and write dest. Supported file types are csv, xlsx, json and html.`
