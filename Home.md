Welcome to the environment_build wiki!

rubyはrbenvで管理しているが・・・
apacheなどのサーバを揃えた環境は、vagrantで作った仮想サーバ上でうごかす。

Mac環境にて

まず。 homebrewで扱えるようにする

`
$ brew tap homebrew/php
$ brew tap homebrew/dupes
`

homebrewでPHPをインストールする。
`
$ brew install php56
`

リンクさせる

`
$ brew link php56
`

参考
http://kayakuguri.github.io/blog/2015/04/15/mac-update-php/