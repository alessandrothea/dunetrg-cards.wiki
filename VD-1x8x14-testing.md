# Setup pipe tools

```
git clone https://github.com/alessandrothea/dunetrg-pipes.git
git clone https://github.com/alessandrothea/dunetrg-cards.git

source dunetrg-pipes/setup_env.sh
source dunetrg-cards/setup_env.sh
```

# Create LArSoft area
```
create_larsoft_area.sh -v v10_20_03d00 trigsim_mark10_v10_20_03d00
cd trigsim_mark10_v10_20_03d00/
source setup_dunesw.sh
cd srcs/
mrb g dunereco
cd dunereco/
git checkout thea/single-apa
cd ../
cd dunetrigger/
git checkout thea/segmented_rawdigits
mrb uc
mrb z
mrb zd
mrbsetenv
mrb i --generator=ninja 
```

# Check
```
lar-piper.py vd_radiols_1x8x14_marley.yaml -n
```