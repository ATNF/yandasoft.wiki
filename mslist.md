The mslist utility is a simple, command-line driven measurement set inspection tool. It uses casacore tasks `MSSummary` and `MSLister`. See documentation on casacore tasks for more information.

# Page contents
* [Running the program](#running-the-program)
* [Configuration parameters](#configuration-parameters)
* [Example](#example)

# Running the program
It can be run with the following command
```
$ mslist [options] MS_filename
```
The mslist program is not parallel/distributed, it runs in a single process.

Casacore tasks `MSSummary` and `MSLister` write to stderr, so to redirect output to a pipe or a file, first redirect stderr to stdout. For example, in bash:
```
$ mslist [options] MS_filename > MS_summary.txt 2>&1
```

# Configuration Parameters

mslist does not accept a configuration parameter file, but does accept a number of command-line options.

| Parameter | Description |
|-----------|-------------|
| `-&#x2011;brief` | Brief listing (default, with verbose). Calls MSSummary function listMain. |
| `-&#x2011;full` | More extensive listing; where, what and how. |
| `-&#x2011;what` | What what observed? (fields, times, etc.) See MSSummary function listWhat. |
| `-&#x2011;how` | How was it observed? (antennas, frequencies, etc.) See MSSummary function listHow. |
| `-&#x2011;tables` | List tables in the measurement set. See MSSummary function listTables. |
| `-&#x2011;data` | Display correlation data. See MSLister documentation. |
| `-&#x2011;verbose` | Verbose output. |

### Additional parameters used with the `--data` option (MSLister parameters)

See MSLister documentation.

Note: There appears to be an error with `--uvrange`.

| Parameter | Default | Example | Description |
|-----------|---------|---------|-------------|
| `-&#x2011;datacolumn=str` | data | corrected | Choose the data column to display. |
| `-&#x2011;field=str` | | | Restrict fields. |
| `-&#x2011;spw=str` | All | ‘0:5~10’ | Restrict spectral windows. |
| `-&#x2011;antenna=str` | All | ‘3&&4;1’ | Restrict antennas. |
| `-&#x2011;timerange=str` | All | ‘<2014/09/14/10:48:50.0’ | Restrict the time range. |
| `-&#x2011;correlation=str` | All | XX | Restrict polarisations. 
| `-&#x2011;scan=str` | All | 8 | Restrict scans. |
| `-&#x2011;uvrange=str` | All | ‘0.1~1klambda’ | Restrict uv range. Seems to compare against u only. Use with care! |
| `-&#x2011;pagerows=int` | 50 | | Set the number of lines to print per page. |
| `-&#x2011;listfile=str` | stdout | | Set an output file. |

[Jump to top](#)

# Example
## Example 1:
```
$ mslist --verbose --full 1641/2015-04-14_071714_ch00000-00511.ms
```
## Example 2:
```
$ mslist --data --antenna='3&&4' --spw='0:5~10' --correlation='XX,YY' 1641/2015-04-14_071714_ch00000-00511.ms
```

[Jump to top](#)