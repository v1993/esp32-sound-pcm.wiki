Welcome to the esp32-sound-pcm wiki!
# API
## Constructor

    SoundProviderPcm(const SoundData *data, SoundPos length, unsigned long int frequency);
You should pass three arguments:
1. Data - array of raw 8-bit samples. It is good idea to write it with `const` modifier to save it to flash.
2. Length - length of array.
3. Frequency - frequency in Hz. If you have no idea what it should be, try `8000` or `16000`.