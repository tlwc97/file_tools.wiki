## data_converter

***

### df(path, df=None)

> function

`If the df parameter is not given an argument, the file referenced by path is read into a pandas.DataFrame and the dataframe is returned. If the df parameter is given a dataframe, the dataframe is written to the file referenced by path and path is returned. Supported file types are csv, xlsx, json and html.`

### string(path, string=None)

> function

`If the string parameter is not given an argument, the file referenced by path is read into a str and the str is returned. If the string parameter is given a str, the str is written to the file referenced by path and path is returned. Supported file types are txt, sql, py and html`

### file(src, dest)

> function

src -> path representing the file to be read

dest -> path representing the file to be written

If src is an html file and dest is a txt file, or vice versa, string is used to read src and write dest. Otherwise df() is used to read src and write dest. Supported file types are csv, xlsx, json and html.
