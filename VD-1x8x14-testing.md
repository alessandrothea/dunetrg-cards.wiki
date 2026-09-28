Environment: SLC7 Apptainer 

# Setup pipe tools

```
git clone https://github.com/alessandrothea/dunetrg-pipes.git
git clone https://github.com/alessandrothea/dunetrg-cards.git

source dunetrg-pipes/setup_env.sh
source dunetrg-cards/setup_env.sh
```

# Create LArSoft area
```
create_larsoft_area.sh -v v10_22_00d01 v10_22_00d01
cd v10_22_00d01/
source setup_dunesw.sh
```

# Check
```
lar-piper.py vd-1x8x14_single_gamma.yaml -n
```