# Library: LiquidCrystal_I2C

## Incompatible

### Compiler output:

`WARNING: library LiquidCrystal_I2C claims to run on avr architecture(s) and may be incompatible with your current board which runs on esp32 architecture(s).`

### Solution:

The sketch will compile without any problems related to this warning.
1. Open directory containing LiquidCrystal_I2C library (e.g. "D:\Arduino\libraries\LiquidCrystal_I2C")
2. Open "library.json"
4. Delete the `,` in line 10
3. Delete line 11-14 (
`"platforms":`
  `[`
    `"atmelavr"`
  `]`)
4. Save changes
5. Open "library.properties"
6. Change line 9 to `architectures=*`
7. Save changes
8. Done!