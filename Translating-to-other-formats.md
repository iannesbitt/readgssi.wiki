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
readgssi also has the ability to export a numpy array file (`.npy`) with a `.json` file filled with header values. This can be useful to save individual radargrams for use with other software or to further analyze with custom python routines.

[`gprpy`](https://github.com/NSGeophysics/GPRPy/) is a great python software suite for analyzing GPR files in much greater depth, and [should soon be able to read](https://github.com/NSGeophysics/GPRPy/issues/4) the `.npy`-`.json` output format. In order to export to GPRpy correctly, you must distance-normalize your radar profiles. This is easiest if you use GPS input to, for example, a SIR 4000, as it will automatically match trace numbers with gps points and output to a file format called DZG. DZGs are easily readable with readgssi, just set the `-N` flag to force distance normalization using the DZG file that's named the same as the DZT you input.

```bash
readgssi -N -f gprpy -i DZT__001.DZT
```
This command will read `DZT__001.DZT` to an array, then read `DZT__001.DZG`. The radar array in DZT__001.DZT will be interpolated to a distance-normalized radar array based on the locations in `DZT__001.DZG`. The output will be named `DZT__001.npy` and `DZT__001.json`. readgssi will assign a value of traces per meter to the header file, which GPRpy should be able to read and use to display the x-axis of your profile in distance units. Distance normalization relies on good GPS reception in order to work effectively, so if you notice anything odd in your normalized profiles, make sure you check the GPS locations to ensure there are no huge spikes or other errors.
