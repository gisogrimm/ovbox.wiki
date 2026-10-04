# Loudspeaker and Headphone Correction

> This feature requires expert settings. Do not use if in doubt.

ovbox can apply a correction filter for headphones and loudspeakers. To do so, activate headphone correction and provide sample frequencies and gains for the left and right channel. At least two sample points are required.

ovbox uses minimum phase FIR filters for correction, which provide stable and causal filtering suitable for real-time audio applications.

## Measurement Procedure

To derive the gains required for loudspeaker or headphone correction, you need to measure the frequency response of your system and calculate correction values. This involves:

1. Generating a known test signal (pink noise)
2. Recording the response at your listening position
3. Calculating correction gains by comparing the measured response to a reference

### Setup and Recording

To set up a pink noise generator in the ovbox, enter this code in the "User provided TASCAR configuration" and press save:

```xml
<session>
  <modules>
    <route channels="1" name="pink" connect_out="system:playback_1">
      <plugins>
        <pink alpha="1" fmin="100" fmax="22000" level="70"/>
      </plugins>
    </route>
  </modules>
</session> 
```

Now visit the local web mixer application and open the "recorder" tab. To record both signals simultaneously:
- For loudspeaker correction: Select the microphone input for the first channel, and the pink noise generator output as a second channel.
- For headphone correction: Connect the output of the pink noise generator to the first channel (reference), and the artificial head/ear simulator microphone output to the second channel (test).

Record several seconds of sound, then download the multi-channel file and process it with the TASCAR toolbox scripts.

### For Loudspeaker Correction

1. Place your measurement microphone at the primary listening position
2. Record the pink noise as it plays through your loudspeakers (this becomes your "test" channel)
3. Record the same pink noise signal directly from the output (this becomes your "reference" channel)
4. Process both channels with the TASCAR script to calculate correction gains

### For Headphone Correction

1. Use a calibrated artificial head or ear simulator with measurement microphones in the ear canals
2. Play the pink noise through the headphones (this becomes your "test" channel)
3. Record the same pink noise signal directly from the output (this becomes your "reference" channel)
4. Process both channels with the TASCAR script to calculate correction gains

> **Note**: For most headphones, correction values can be downloaded from established measurement databases:
> - [AutoEq](https://github.com/jaakkopasanen/AutoEq)
> - [OPRA Project](https://github.com/opra-project/OPRA)
>
> These databases provide pre-measured correction filters for hundreds of headphone models, eliminating the need for custom measurements in most cases.

## TASCAR Correction Script

The TASCAR toolbox provides scripts for GNU/Octave, Matlab, and Python to calculate loudspeaker gains by comparing the frequency response of two audio files:

- GNU/Octave and Matlab: [tascar_get_spkgains_from_file.m](https://github.com/gisogrimm/tascar/blob/c9f842649b835591f1cc708c8d367f378e52d4f6/scripts/tascar_get_spkgains_from_file.m)
- Python: [tascar_get_spkgains_from_file.py](https://github.com/gisogrimm/tascar/blob/c9f842649b835591f1cc708c8d367f378e52d4f6/scripts/tascar_get_spkgains_from_file.py)

### Python Script Usage

The provided Python script `tascar_get_spkgains_from_file.py` calculates loudspeaker correction gains by comparing the frequency response of a reference recording (direct output) with a test recording (response at listening position).

#### Command Line Arguments

- `fileref`: Path to the reference audio file (WAV). This should be a recording of the pink noise signal captured directly from the output before it reaches the loudspeaker/headphones.
- `filetest`: Path to the test audio file (WAV). This should be a recording of the pink noise signal captured at the listening position (through the loudspeaker or in the ear canals for headphones).
- `--cfmin`: Minimum center frequency (Hz). Default: 20.0
- `--cfmax`: Maximum center frequency (Hz). Default: 20000.0
- `--bpo`: Bands per octave. Default: 3.0 (higher values = finer frequency resolution)
- `--overlap`: Overlap factor for bandpass filtering. Default: 0.5
- `--channel`: Input channel (0-based). Default: 0

#### Output Format

The script outputs two lines:
- `vfreq`: Space-separated list of center frequencies (Hz)
- `vgain`: Space-separated list of gain corrections (dB) corresponding to each frequency

These values can be directly entered into the ovbox correction interface.

#### Example Usage

```bash
# Standard measurement with 3 bands per octave
python tascar_get_spkgains_from_file.py reference.wav test.wav

# High-resolution measurement with 6 bands per octave
python tascar_get_spkgains_from_file.py reference.wav test.wav --bpo 6

# Limited frequency range for focused correction
python tascar_get_spkgains_from_file.py reference.wav test.wav --cfmin 100 --cfmax 22000
```

### How It Works

The script:
1. Loads both audio files and ensures they have matching sampling rates
2. Extracts the specified channel from multi-channel files
3. Converts integer audio data to floating-point format
4. Calculates octave-band levels for both recordings using a custom bandpass filtering method with cosine-weighted overlap regions
5. Computes the difference between reference and test band levels to determine required corrections
6. Outputs the frequencies and corresponding gain corrections in dB

### Important Notes

- Ensure your measurement microphone is calibrated for accurate absolute corrections. Uncalibrated measurements can still be used for relative corrections, but absolute accuracy will be compromised.
- For best results, use a high-quality measurement microphone and place it precisely at the listening position.
- For headphones, use a calibrated artificial head or ear simulator for accurate measurements, or use pre-measured corrections from established databases.
- The correction is applied as a minimum phase FIR filter in the ovbox, which provides stable and causal filtering suitable for real-time audio applications.
- Always verify your corrections by listening to familiar content after applying the correction filter. The mathematical correction may not always align with subjective preferences.

> **Note**: For headphones, pre-measured corrections from AutoEq or OPRA are often more reliable than custom measurements, as they use standardized measurement setups and extensive averaging across multiple units.