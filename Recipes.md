Please add your recipes!

	## Title

	Short Description

	Requirements:
	- XXXX

	```shell
	fz-browse ....
	```


### Search text contents

Show [ripgrep](https://github.com/BurntSushi/ripgrep) search results 

- Requirements:
  - [ripgrep](https://github.com/BurntSushi/ripgrep)
  - [jq](https://stedolan.github.io/jq/)

```shell
fz-browse --run $'rg --ignore-case {input} --json | jq \'if .type == "begin" or .type == "match" then . else empty end | [.data.path.text, .data.lines.text] | @tsv\' -r' --preview "rg --context 5 {input} {target}"
```

### Search PDF and epub books

Show [ripgrep-all](https://github.com/phiresky/ripgrep-all) search results

- Requirements:
  - [ripgrep-all](https://github.com/phiresky/ripgrep-all)
  - [jq](https://stedolan.github.io/jq/)

```shell
fz-browse --run $'rga --ignore-case {input} --json | jq \'if .type == "begin" or .type == "match" then . else empty end | [.data.path.text, .data.lines.text] | @tsv\' -r' --preview "rga --context 5 {input} {target}" --cwd "/Path/To/Your/BookDir"
```

### Search Images by Exif data

Search Images using exiftool.

- Requirements:
  - [ExifTool](https://exiftool.org/)

```shell
fz-browse --run $'find -E . -iregex ".*\.(jpg|gif|png|jpeg)$" -print0 | xargs -0 exiftool -q -m -p \'$Directory/$Filename  $DateTimeOriginal  $Comment\' | grep {input} | awk \'{print $1}\'' --preview "echo {target}"
```

https://user-images.githubusercontent.com/19714/163715229-e05b8a7e-7708-41a1-bd07-316a177d9f35.mp4
