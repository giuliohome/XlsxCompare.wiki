# Library usage

The library is developer in F# 4.6 and its usage is shown in the [Script.fsx](https://bitbucket.org/giuliohome2015/xlsxcompare/src/master/Script.fsx)

## Initialization

We can start with the following

```
#!fsharp
let comp = XlsxCompare()
comp.initFirstXlsx first_xlsx_path sheet_name layout_map xlsx_tag tag_show_fun new_sqlite_path

```

## Layout

There are 4 types of excel cell types provided, but basically the sqlite philosophy is *typeless* so we really want to reduce all values to *text-like*. See below for syntax details

```
#!fsharp
    [|
        {colType = DateCol; Name = "Registration Date"}; 
        {colType = StringCol; Name = "ContrKey"};
        {colType = IntCol; Name =  "TC Order"};
        {colType = FloatCol; Name =  "Market Value"};
    |] 
```

## Next imports

For the next imports the assumptions are

* same layout for all the excel files
* path to the already created sqlite db: the logbook
* imports must be in ascending order of tags: 
     e.g. for `DateTime` tags, newer imports have more recent dates

## Producing the LogBook

Two output formats: a sequence for embedded usage and a file `.xlsx` for a standalone utility.
See the [test for log changes](https://bitbucket.org/giuliohome2015/xlsxcompare/src/master/Test%20produce%20log.fsx)

Have fun!
