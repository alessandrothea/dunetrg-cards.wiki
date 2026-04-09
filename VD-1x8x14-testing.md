```
create_larsoft_area.sh -v v10_20_03d00 trigsim_mark10_v10_20_03d00
cd trigsim_mark10_v10_20_03d00/
source setup_dunesw.sh
cd srcs/
mrb g dunereco
cd dunereco/
git co thea/single-apa
cd ../
cd dunetrigger/
git co thea/segmented_rawdigits
mrb uc
mrbsetenv
ninja -C ${MRB_BUILDDIR} -k 0 install 
```
