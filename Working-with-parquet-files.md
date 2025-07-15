## Intro

duckdb can do loads of clever things. I've been using it simply as a way of looking at parquet files in a terminal.

If you want to manipulate or join data then you actually want to start a session, which will drop you into a sqlite/psql like environment. I'm not going to explain that because you're probably doing something specific I won't have thought of. Best read the docs. 

If you want a few tips on just looking at parquet files in your terminal read on. 

## Docs and Install

https://duckdb.org/docs/stable/clients/cli/overview

## Some simple commands to look at parquet files

* `duckdb -c "SELECT * FROM read_parquet('AB10.parquet')" // Will truncate output`
* `duckdb -box -c "SELECT * FROM read_parquet('AB10.parquet')" // Won't truncate output`
* `duckdb -c "SELECT * FROM read_parquet('AB10.parquet') WHERE ballot_ids != [] order by uprn; // filter and order data"`
* `duckdb -c "SELECT * FROM read_parquet('AB10.parquet') LIMIT 10;" // read a subset of data` 
* `duckdb -json|csv|markdown -c "SELECT * FROM read_parquet('AB10.parquet')" // Output data in a different format.`

DuckDB also has an AWS S3 adaptor built-in, so, when authenticated, you can:

`duckdb -c "SELECT * FROM 's3://dc-data-baker-results-bucket/current_elections_parquet/AB10.parquet';"`

## Web interface

`duckdb -ui` will open a notebook at a web interface that lets you run queries in a web browser. 

## Other options

* [Tad](https://www.tadviewer.com/) - Desktop viewer. Seems to work great, except when it doesn't - I haven't discerned the pattern, but get some random crashes/failures. I use this quite a bit too. It is a self explanatory gui that can be launced from the terminal with `tad myfile.parquet`. 
* [tabiew](https://github.com/shshemi/tabiew/) - TUI viewer. I haven't had much success with this, but am keeping an eye on it as it seems to be in active development.
* [DBeaver](https://dbeaver.io/) - general database GUI with Parquet file support
