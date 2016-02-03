# jQueryGantt for Kintone

***

Hi everyone, I am trying to build a gantt chart for Kintone, which provided by a Japanese company.
The gantt chart uses modal and the source was forked from robicch/jQueryGantt.

# Known Issues

1. UI関連：日付表示順番
2. record.length> 100, can not get all records -> now I set the limit 200, available for most projects
3. Critical Path
4. in Kintone evn we can not load font, so I use UTF-8 to rewrite the button bar
5. 日本の祝日を要追加