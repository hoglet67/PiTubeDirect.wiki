This page shows the available Pi VDU Driver fonts.

The following program is used to dump the fonts:
```
   10 MODE 31
   20 VDU 19,15,7;0;
   30 VDU 23,1,0;0;0;0;
   40 N=0
   50 REPEAT
   60 VDU 12
   70 VDU 23,19,0,0,2,2;0;0
   80 VDU 23,19,128,N;0;0;0
   90 PRINT " (font number ";N;")"'
  100 VDU 23,19,0,N;0;0;0
  110 FOR I=0 TO 1
  120 IF I=1 PRINT
  130 VDU 23,19,1,2-I,2-I;0;0;
  140 VDU 23,19,3,I;0;0;0
  150 FOR A=0 TO 255
  160 VDU 27,A
  170 IF A MOD 32=31 PRINT
  180 NEXT
  190 NEXT
  200 Z=GET
  210 N=N+1
  220 UNTIL FALSE
```

Each font is shown twice:
- without character rounding (and a font scale of 2)
- with character rounding (and a font scale of 1)

In most cases the effect of character rounding is subtle (or non-existant). But it significantly improves font 22 (SCRIPT) and the fonts 32-39 (the SAA505x for which it is designed).

The following screen shots were captured using cheap HDMI capture dongle. The Pi was running at 1920x1080, and MODE 31 (800x600) was used, which is why there are some scaling artifacts.

(If I get the time I'll try to recapture these without the scaling artifcacts)

[[vdu/fonts/font_00.jpg]]

[[vdu/fonts/font_01.jpg]]

[[vdu/fonts/font_02.jpg]]

[[vdu/fonts/font_03.jpg]]

[[vdu/fonts/font_04.jpg]]

[[vdu/fonts/font_05.jpg]]

[[vdu/fonts/font_06.jpg]]

[[vdu/fonts/font_07.jpg]]

[[vdu/fonts/font_08.jpg]]

[[vdu/fonts/font_09.jpg]]

[[vdu/fonts/font_10.jpg]]

[[vdu/fonts/font_11.jpg]]

[[vdu/fonts/font_12.jpg]]

[[vdu/fonts/font_13.jpg]]

[[vdu/fonts/font_14.jpg]]

[[vdu/fonts/font_15.jpg]]

[[vdu/fonts/font_16.jpg]]

[[vdu/fonts/font_17.jpg]]

[[vdu/fonts/font_18.jpg]]

[[vdu/fonts/font_19.jpg]]

[[vdu/fonts/font_20.jpg]]

[[vdu/fonts/font_21.jpg]]

[[vdu/fonts/font_22.jpg]]

[[vdu/fonts/font_23.jpg]]

[[vdu/fonts/font_24.jpg]]

[[vdu/fonts/font_25.jpg]]

[[vdu/fonts/font_26.jpg]]

[[vdu/fonts/font_27.jpg]]

[[vdu/fonts/font_28.jpg]]

[[vdu/fonts/font_29.jpg]]

[[vdu/fonts/font_30.jpg]]

[[vdu/fonts/font_31.jpg]]

[[vdu/fonts/font_32.jpg]]

[[vdu/fonts/font_33.jpg]]

[[vdu/fonts/font_34.jpg]]

[[vdu/fonts/font_35.jpg]]

[[vdu/fonts/font_36.jpg]]

[[vdu/fonts/font_37.jpg]]

[[vdu/fonts/font_38.jpg]]

[[vdu/fonts/font_39.jpg]]

[[vdu/fonts/font_40.jpg]]
