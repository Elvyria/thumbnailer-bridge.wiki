## [lf](https://github.com/gokcehan/lf)
```sh
# ${XDG_CONFIG_HOME:-~/.config}/lf/lfrc

set previewer previewer.sh

cmd on-cd &{{
    case $PWD in
	    "$XDG_CACHE_HOME:-$HOME/.cache"/thumbnails/*) exit 0 ;;
    esac

    thumbnailer-bridge -f x-large "$PWD"/*
}}

on-cd
```
Your preview script might contain something like this. (Example for [*kitty* 0.29.0](https://sw.kovidgoyal.net/kitty/))
```sh
# previewer.sh

file=$1 ; width=$2 ; height=$3 ; x=$4 ; y=$5

flavor='x-large'

png=$(thumbnailer-bridge -f $flavor -t "$file") \
	&& kitten icat --engine builtin --transfer-mode file --stdin no --place "${width}x${height}@${x}x${y}" "$png" < /dev/null > /dev/tty \
	|| file -Lb --mime-type -- "$file"

exit 1

```