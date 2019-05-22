Sniffing the USB port (under Windows; under OS X the actual burning commands sent additional data not present under Windows, but it was all zeroes, so some sort of padding) we deciphered the following:

## Fan On

    04 00 04 00

## Fan Off

    05 00 04 00

## Connect to Device

    0a 00 04 00

## Clear Print

    01 00 07 00 00 00 00

## Back to Starting Point

    17 00 04 00

## Down Arrow (from "starting point")

    01 00 07 00 00 00 63

## Frame Positioning

    0d 00 07 02 a3 00 a5

## Stop Frame Positioning

    0e 00 04 00

## Print single (text) period

```
09 00 1a 00 0a 03 e8 00 81 00 0f e0 00 00 00 00 00 00 00 00 00 00 00 00 00 00
09 00 1a 00 0a 03 e8 00 82 00 1f e0 00 00 00 00 00 00 00 00 00 00 00 00 00 00
09 00 1a 00 0a 03 e8 00 83 00 3f f0 00 00 00 00 00 00 00 00 00 00 00 00 00 00
09 00 1a 00 0a 03 e8 00 84 00 7f fc 00 00 00 00 00 00 00 00 00 00 00 00 00 00
09 00 1a 00 0a 03 e8 00 85 00 ff fe 00 00 00 00 00 00 00 00 00 00 00 00 00 00
09 00 1a 00 0a 03 e8 00 86 00 ff fe 00 00 00 00 00 00 00 00 00 00 00 00 00 00
09 00 1a 00 0a 03 e8 00 87 00 ff fe 00 00 00 00 00 00 00 00 00 00 00 00 00 00
09 00 1a 00 0a 03 e8 00 88 00 ff fe 00 00 00 00 00 00 00 00 00 00 00 00 00 00
09 00 1a 00 0a 03 e8 00 89 00 ff fe 00 00 00 00 00 00 00 00 00 00 00 00 00 00
09 00 1a 00 0a 03 e8 00 8a 00 ff fe 00 00 00 00 00 00 00 00 00 00 00 00 00 00
09 00 1a 00 0a 03 e8 00 8b 00 ff fe 00 00 00 00 00 00 00 00 00 00 00 00 00 00
09 00 1a 00 0a 03 e8 00 8c 00 ff fe 00 00 00 00 00 00 00 00 00 00 00 00 00 00
09 00 1a 00 0a 03 e8 00 8d 00 7f fc 00 00 00 00 00 00 00 00 00 00 00 00 00 00
09 00 1a 00 0a 03 e8 00 8e 00 3f fc 00 00 00 00 00 00 00 00 00 00 00 00 00 00
09 00 1a 00 0a 03 e8 00 8f 00 3f f8 00 00 00 00 00 00 00 00 00 00 00 00 00 00
09 00 1a 00 0a 03 e8 00 90 00 3f f0 00 00 00 00 00 00 00 00 00 00 00 00 00 00
09 00 1a 00 0a 03 e8 00 91 00 07 c0 00 00 00 00 00 00 00 00 00 00 00 00 00 00
16 00 04 00
```
