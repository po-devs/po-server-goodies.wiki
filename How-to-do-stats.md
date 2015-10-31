First, you should have the stats plugin loaded. `/loadstats` to load the stats plugin.

Then, when you want to compile stats:

- Remove usage statistics plugin
On server:
`/unloadstats`

- Update statistics
On shell:
```
./StatsExtracter
cd usage_stats
python archive_usagestats.py month year
mv raw raw.bk
mkdir raw
./gen_past-stats_index.sh > formatted/Past\ Stats/index.html
```

- Reload the plugin
`/loadstats`