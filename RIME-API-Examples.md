## Get RIME engine object
`r = $sys.mRime`

## See available schemes

```
l = r.get_available_schema_list();
print(l)
```
Example result
```
[{name=朙月拼音, schema_id=luna_pinyin}, {name=X-SAMPA, schema_id=ipa_xsampa}, {name=袖珍简化字拼音, schema_id=pinyin_simp}, {name=五笔·拼音, schema_id=wubi_pinyin}]
```

## Get selected schemes
```
ss = r.get_selected_schema_list()
print(ss)
```

## Select a scheme by ID (using "wubi_pinyin" as an example)
```
r.select_schemas(["wubi_pinyin"])
```
