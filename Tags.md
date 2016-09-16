* Tags

Tags are placeholders that can be used in expressions to make your dashboard dynamic. They can be used in [[Lua]] scripts or simply be printed.

All properties that accept tags will open a tag picker dialog when clicking the little triangle next to the property value. The selected tag will be inserted at the cursor position.

** Counter Tags

| Tag      | Description                       | Example   |
| {c_elapsed}        | Seconds elapsed since loaded   | 50  |
| {c_0_100_2_st}     | 0 to 100 in 2s, then stop   | 50  |
| {c_0_100_2_rp}     | 0 to 100 in 2s, then repeat   | 50  |
| {c_0_100_2_rv}     | 0 to 100 in 2s, then reverse   | 50  |
| {c_0_100_2_rv_2}   | As above with 2s start delay   | 50  |

** Date Tags

| Tag      | Description                       | Example   |
| {dd}     | Day in month                      | 9         |
| {ddz}    | Day in month (with leading zero)  | 09        |
| {ddy}    | Day in year                       | 282       |
| {ddw2}   | Day of week                       | Th        |
| {ddw}    | Day of week                       | Thu       |
| {ddww}   | Day of week                       | Thursday  |
| {ddw0}   | Day of week (Sun = 0, Sat = 6)    | 5         |
| {ddim}   | Days in current month             | 31        |
| {dn}     | Month in year                     | 1         |
| {dnn}    | Month in year                     | 01        |
| {dnnn}   | Month in year                     | Jan       |
| {dnnnn}  | Month in year                     | January   |
| {dy}     | Year (2 digits)                   | 14        |
| {dyy}    | Year (4 digits)                   | 2014      |
| {dwm}    | Week in month                     | 4         |
| {dw}     | Week in year                      | 40        |

** Time Tags

| Tag      | Description                       | Example   |
| {dh}     | Hour in day (1-12)                           | 9           |
| {dh11}   | Hour in day (0-11)                           | 21          |
| {dh24}   | Hour in day (1-24)                           | 9           |
| {dh23}   | Hour in day (0-23)                           | 21          |
| {dht}    | Hour in day text (1-12)                      | nine        |
| {dh24t}  | Hour in day text (1-24)                      | twenty-one  |
| {dhz}    | Hour in day (1-12) (with leading zero)       | 09          |
| {dh11z}  | Hour in day (0-11) (with leading zero)       | 21          |
| {dh24z}  | Hour in day (1-24) (with leading zero)       | 09          |
| {dh23z}  | Hour in day (0-23) (with leading zero)       | 21          |
| {dm}     | Minute in hour                               | 7           |
| {dmz}    | Minute in hour (with leading zero)           | 07          |
| {dhtt}   | Hour in day (1-12 tens)                      | 0           |
| {dhto}   | Hour in day (1-12 ones)                      | 9           |
| {dh11tt} | Hour in day (0-11 tens)                      | 0           |
| {dh11to} | Hour in day (0-11 ones)                      | 9           |
| {dh24tt} | Hour in day (1-24 tens)                      | 0           |
| {dh24to} | Hour in day (1-24 ones)                      | 9           |
| {dh23tt} | Hour in day (0-23 tens)                      | 0           |
| {dh23to} | Hour in day (0-23 ones)                      | 9           |
| {dmz}    | Minute in hour (with leading zero)           | 07          |
| {dmt}    | Minute in hour (tens)                        | 3           |
| {dmo}    | Minute in hour (ones)                        | 1           |
| {dmat}   | Minute in hour text (all)                    | thirty one  |
| {dmtt}   | Minute in hour text (tens)                   | thirty      |
| {dmot}   | Minute in hour text (ones)                   | one         |
| {ds}     | Second in minute                             | 2           |
| {dsz}    | Second in minute (with leading zero)         | 02          |
| {da}     | AM/PM                                        | AM          |
| {dss}    | Milliseconds                                 | 32          |
| {dssz}   | Milliseconds (with leading zeros)            | 032         |
| {dsps}   | Seconds * 1000 + milliseconds                | 1207        |
| {dz}     | Timezone                                     | BST         |
| {dtp}    | Time (% 24 hours)                            | 0.74        |
| {drh}    | Rotation value for hour (12h, adj for mins)  | 290         |
| {drh24}  | Rotation value for hour hand (24h, adj for mins)           | 145         |
| {drh0}   | Rotation value for hour hand (12h)           | 270         |
| {drm}    | Rotation value for min hand (adj for secs)   | 242         |
| {drs}    | Rotation value for second hand               | 156         |
| {drss}   | Rotation smooth value for second hand        | 156.2       |
| {drms}   | Rotation value for milliseconds              | 193.4       |

** Sensor Tags

| Tag      | Description                       | Example   |
| {sax}     | Accelerometer X                            | 0.5       |
| {say}     | Accelerometer Y                            | 0.5       |
| {saz}     | Accelerometer Z                            | 0.5       |
| {sgx}     | Gyroscope X                                | 0.5       |
| {sgy}     | Gyroscope Y                                | 0.5       |
| {sgz}     | Gyroscope Z                                | 0.5       |