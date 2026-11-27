---
name: thermorawfileparser
description: Convert Thermo RAW mass spectrometry files to open formats on any operating system. Use when the user has Thermo .raw files and wants mzML, MGF, or Parquet files, needs to convert RAW files before a search or another analysis on Linux or macOS, wants the metadata of a RAW file, single spectra or extracted ion chromatograms from a RAW file, or when user mentions ThermoRawFileParser.
---

# ThermoRawFileParser

ThermoRawFileParser reads Thermo RAW files and writes mzML, indexed mzML, MGF, or Parquet,
on Linux, macOS, and Windows. It can also write the metadata of a run, return single spectra,
and extract ion chromatograms.

These notes are for ThermoRawFileParser 2.0.0. The tool's own documentation is the authority:
see "References" at the end for anything not covered here.

## Install

- Download the release for the operating system from
  https://github.com/CompOmics/ThermoRawFileParser/releases and unzip it. The Linux, macOS,
  and Windows packages are self-contained: run the `ThermoRawFileParser` program in the folder.
- The smaller `net8` package needs the .NET 8 runtime and runs as
  `dotnet ThermoRawFileParser.dll`.
- It is also on Bioconda (`thermorawfileparser`) and in BioContainers, where the command is
  `ThermoRawFileParser.sh`. Check `--version` there: versions before 1.5 run on Mono, as
  `mono ThermoRawFileParser.exe`, and lack some of the options below.
- It uses Thermo's RawFileReader library, which has its own licence (`THERMO_LICENSE` in the
  repository).

## API

ThermoRawFileParser can be used in three ways:

- **Command line:** the main way, with the subcommands `query` and `xic` next to conversion.
- **Graphical interface:** ThermoRawFileParserGUI, a separate Java program.
- **Galaxy:** the tool is in the Galaxy ToolShed and on the European Galaxy server.

There is no Python interface. From a script, call the program and read its output files.

### Command line

Options only work in the form `-option=value`.

```bash
ThermoRawFileParser -i=run.raw                         # indexed mzML next to the RAW file
ThermoRawFileParser -d=raw_folder -o=out -f=0          # every RAW file in a folder, to MGF
ThermoRawFileParser -i=run.raw -o=out -f=1 -m=0 -g     # gzipped mzML and a metadata file
```

| Option | Effect |
|---|---|
| `-i`, `-d` | one RAW file, or a folder of RAW files |
| `-o`, `-b` | the output folder, or the output file; without them the input folder is used |
| `-f` | `0` MGF, `1` mzML, `2` indexed mzML (default), `3` Parquet, `4` none |
| `-m` | metadata as `0` JSON or `1` text; `-c` sets its file name |
| `-g` | gzip the output |
| `-L` | the MS levels to keep, such as `-L=2` or `-L=1-2` |
| `-p` | no peak picking, optionally for chosen levels, such as `-p=1` |
| `-s` | write to standard output |
| `-l` | logging, from `0` silent to `4` errors only |

### query and xic

```bash
ThermoRawFileParser query -i=run.raw -n="1-5, 20" -b=spectra.json
ThermoRawFileParser xic -i=run.raw -j=xic_input.json -b=xic.json
```

`query` returns the spectra of the given scan numbers. `xic` returns one chromatogram for
each entry of a JSON list. An entry holds `mz` with `tolerance` (and `tolerance_unit`, `ppm`
by default), or `mz_start` with `mz_end`, or a peptide `sequence` with `tolerance`.
`rt_start`, `rt_end`, `scan_filter`, and `comment` are optional. `xic -p` prints an example.

## Input

- **RAW files:** Thermo `.raw` files only, as one file or as a folder. Files from other
  vendors are not read, also when they carry the same extension.

Six things to check:

1. `-m` without `-f` writes the metadata file only. Give both to get spectra and metadata.
2. Peak picking is on by default, so spectra are written as centroids, which is what most
   search engines expect. With `-p`, spectra acquired in profile mode stay in profile mode,
   and the file becomes several times larger.
3. The MGF file holds the MS2 spectra only. Use mzML when the MS1 spectra are needed.
4. In a folder, one failing file does not stop the others. The exit code is then not zero,
   and the last line of the log gives the number of errors and warnings. Read that line and
   check that every expected output file is there. `-w` also counts warnings as errors.
5. The extension follows the format: `-b=name.txt -f=0` writes `name.txt.mgf`.
6. In `xic`, retention times are in minutes, and an unknown key in the JSON is an error.

## Output

- **mzML:** `<name>.mzML`, indexed unless `-f=1`, with all MS levels and a chromatogram.
- **MGF:** `<name>.mgf`, with the scan number in `TITLE` and `SCANS`, and `RTINSECONDS`.
- **Parquet:** `<name>.mzparquet`, a long table with one row per peak: `scan`, `level`,
  `rt`, `mz`, `intensity`, `ion_mobility`, the isolation window, and the precursor.
- **Metadata:** `<name>-metadata.json` or `.txt`, with the instrument model and serial
  number, the number of MS1 and MS2 spectra, the retention time and m/z ranges, and the
  fragmentation types.
- **query:** a JSON list of spectra with `mzs`, `intensities`, and `attributes`.
- **xic:** a JSON file with `Content`, a list of chromatograms that each hold
  `RetentionTimes` and `Intensities`.
- **Next step:** the mzML and MGF files are the spectrum input of the `ms2rescore` and
  `dia-search` skills.
- **Report:** tell the user the files that were converted, the format, the number of MS1 and
  MS2 spectra from the metadata, and every error or warning.

## Citation

Hulstaert N., Shofstahl J., Sachsenberg T., Walzer M., Barsnes H., Martens L.,
Perez-Riverol Y. ThermoRawFileParser: Modular, Scalable, and Cross-Platform RAW File
Conversion. *Journal of Proteome Research* 19, 537-542 (2020).
doi:10.1021/acs.jproteome.9b00328

## References

These sources are maintained by the developers. Read them when a task goes beyond these
notes, when the installed version is newer than the one checked here, or when
ThermoRawFileParser does not behave as described. Where the installed tool and these notes
disagree, the tool is right.

- **README:** https://github.com/CompOmics/ThermoRawFileParser
- **Release notes:** https://github.com/compomics/ThermoRawFileParser/wiki/ReleaseNotes
- **Built-in help:** `ThermoRawFileParser --help`, and `--help` on `query` and `xic`, for the
  exact options of the installed version
- **Graphical interface:** https://github.com/compomics/ThermoRawFileParserGUI
- **Issues:** https://github.com/CompOmics/ThermoRawFileParser/issues, for known problems and
  for reporting behaviour that differs from the documentation
