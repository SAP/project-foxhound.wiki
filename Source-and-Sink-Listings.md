Extract the source and sink names using these handy commands:

# Sources

```
grep -ir --exclude-dir=obj-* MarkTaintSource | grep -o -P '(?<=\").*(?=\")' | sort | uniq > sources.txt
```

# Sinks

```
grep -ir --exclude-dir=obj-* ReportTaintSink | grep -o -P '(?<=\").*(?=\")' | sort | uniq > sinks.txt
```
