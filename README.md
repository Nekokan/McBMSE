
# McBMSE - macOS Native Be-Music Sequence Editor

McBMSEはmacOS専用のBMSエディターです。
BMSEと同じ使用感を目指し、一部コードを流用しています。


McBMSE is a BMS editor designed exclusively for macOS. 
It's intended for the same usability as BMSE and partialy uses the ported source code from BMSE.




## レポジトリについて - About this repository

ソースコードは非公開ですが、唯一例外として言語ファイルを公開、Pull Requestを受け付けます。
細かい修正のほか、新規言語の追加を歓迎いたします。

同時にバグ報告と新機能のリクエストをIssuesページにて受け付けます。
必要に応じてテンプレートを使用してください。


While the source code is not publicly available, an exception is made for language files, for which pull requests are welcome. 
We invite both minor fixes and the addition of new languages. 

Additionally, bug reports and feature requests can be submitted via the Issues page.
Please use the templetes where applicable.




## langファイルの追加について - To add a language file

新規言語を追加したい場合、言語ファイルのいずれか（おそらくほとんどの場合`english.ini`）を翻訳し、
ファイル名をその言語の英語名にしてPull Requestしてください。
言語ファイルのフォーマットはUTF-8で書かれたWindowsの`.ini`形式です。
言語ファイルはBMSEと共用することができ、BMSE側リポジトリにも反映させます。


If you want to add a language, please translate one of the existing language files (in most cases, it's `english.ini`), 
rename the file to the English name of the target language, 
and submit a pull request. 
The language files use the Windows `.ini` format and are encoded in UTF-8. 
Since these files are compatible with the original BMSE, we intend to incorporate any updates into the BMSE repository as well.

