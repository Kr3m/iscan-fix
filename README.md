# iscan-fix
iscan driver fix for Epson v500 on Ubuntu 24.04

## Instructions

1. sudo apt install xsltproc
1. sudo dpkg -i iscan-data_1.39.2-1_all.deb
1. sudo dpkg -i iscan_2.30.4-2_fixed_amd64.deb
1. sudo dpkg -i iscan-plugin-gt-x770_2.1.3-1_amd64.deb
1. sudo apt --fix-broken install (optional if needed)
