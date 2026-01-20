# riva-gisks

Magisk Modules for modifying system files - Riva.

tl;dr - Instead of modifying system configuration, it is easier to make Magisk modules that update these configurations in a systemless manner. 
It takes much less time than building the whole ROM myself and also is much more repeatable.
This repo holds a set of modifications I have made for my Xiaomi Redmi 5A.

## How to install?

TBD. For now you can copy these folders into `/data/adb/modules/`.


## Configuration changes

### riva_less_loud

The earphones are a bit too loud at their lowest, and the phone distorts the noise at low volumes (presumably due to high amounts of amplification).

In MIUI, you can combat this (strangely) by selecting a Region like Finland (where there are regulations for noise levels).
Here, I resort to reducing the Digital volume for the mixer configurations.
