### CSV output
```bash
readgssi -i DZT__001.DZT -o test.csv -f CSV
```
Translates radar data array to CSV format, if that's your cup of tea. One might use this to export to Matlab. One CSV will be written per channel. The script will rename the output to 'test_100MHz.csv' automatically. No header information is included in the CSV.

```bash
readgssi -i DZT__001.DZT -s 8 -w -r -o test.csv -f CSV
```
Applies 8x stacking, dewow, and background removal filters before exporting to CSV.

### numpy binary/json header output
readgssi also has the ability to export a numpy array file (`.npy`) with a `.json` file filled with header values. This can be useful to save individual radargrams for use with other software or to further analyze with custom python routines. [`gprpy`](https://github.com/NSGeophysics/GPRPy/) is a great python software suite for analyzing GPR files in much greater depth, and [should soon be able to read](https://github.com/NSGeophysics/GPRPy/issues/4) the `.npy`-`.json` output format.