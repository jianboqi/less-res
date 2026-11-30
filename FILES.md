# 各文件放在哪里 / Where to put the files

手动下载请保留原文件名。下表的目录均相对于 `data/atmospheric-optics-database/`。
Keep the original filenames. The paths below are relative to `data/atmospheric-optics-database/`.

手动文件可以直接平铺在对应的 `shortwave/` 或 `thermal/`。自动下载使用表中的完整子目录。
For a manual download, the top-level `shortwave/` or `thermal/` folder is sufficient. Automatic downloads use the full paths shown.

[使用说明 / Usage](README.md) · [波长覆盖图 / Coverage](https://jianboqi.github.io/less-res/)

## 短波 / Shortwave · 250–3125 nm

| 下载 / Download | 相对目录 / Relative folder | MB |
| --- | --- | ---: |
| [black-carbon.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/black-carbon.h5) | `shortwave/aerosol/` | 0.16 |
| [mineral-dust.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/mineral-dust.h5) | `shortwave/aerosol/` | 1.52 |
| [sea-salt.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/sea-salt.h5) | `shortwave/aerosol/` | 4.18 |
| [water-soluble.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/water-soluble.h5) | `shortwave/aerosol/` | 2.07 |
| [CH4.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/CH4.h5) | `shortwave/gas-absorption/` | 52.64 |
| [CIA.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/CIA.h5) | `shortwave/gas-absorption/` | 34.18 |
| [CO.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/CO.h5) | `shortwave/gas-absorption/` | 88.66 |
| [CO2.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/CO2.h5) | `shortwave/gas-absorption/` | 50.55 |
| [H2O.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/H2O.h5) | `shortwave/gas-absorption/` | 310.01 |
| [N2O.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/N2O.h5) | `shortwave/gas-absorption/` | 53.21 |
| [NO2.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/NO2.h5) | `shortwave/gas-absorption/` | 10.05 |
| [O2.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/O2.h5) | `shortwave/gas-absorption/` | 198.12 |
| [O3.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/O3.h5) | `shortwave/gas-absorption/` | 52.00 |
| [SO2.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/SO2.h5) | `shortwave/gas-absorption/` | 2.98 |
| [Rayleigh.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/Rayleigh.h5) | `shortwave/gas-scattering/` | 0.09 |
| [presets.json](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/presets.json) | `shortwave/aerosol/` | 0.00 |
| [liquid-water-250-900nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/liquid-water-250-900nm.h5) | `shortwave/liquid-cloud/` | 1608.08 |
| [liquid-water-900-3125nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/liquid-water-900-3125nm.h5) | `shortwave/liquid-cloud/` | 1301.14 |
| [baum-v3.6.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/baum-v3.6.h5) | `shortwave/ice-cloud/` | 174.27 |

## 热红外 / Thermal infrared · 3125–14000 nm

| 下载 / Download | 相对目录 / Relative folder | MB |
| --- | --- | ---: |
| [CH4-3125-8000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/CH4-3125-8000nm.h5) | `thermal/gas-absorption/` | 867.79 |
| [CH4-8000-14000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/CH4-8000-14000nm.h5) | `thermal/gas-absorption/` | 91.88 |
| [CIA-3125-8000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/CIA-3125-8000nm.h5) | `thermal/gas-absorption/` | 167.94 |
| [CIA-8000-14000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/CIA-8000-14000nm.h5) | `thermal/gas-absorption/` | 123.22 |
| [CO-3125-8000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/CO-3125-8000nm.h5) | `thermal/gas-absorption/` | 340.79 |
| [CO-8000-14000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/CO-8000-14000nm.h5) | `thermal/gas-absorption/` | 0.51 |
| [CO2-3125-8000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/CO2-3125-8000nm.h5) | `thermal/gas-absorption/` | 910.73 |
| [CO2-8000-14000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/CO2-8000-14000nm.h5) | `thermal/gas-absorption/` | 202.97 |
| [H2O-3125-8000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/H2O-3125-8000nm.h5) | `thermal/gas-absorption/` | 1158.11 |
| [H2O-8000-14000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/H2O-8000-14000nm.h5) | `thermal/gas-absorption/` | 154.09 |
| [H2O-H2O-3125-8000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/H2O-H2O-3125-8000nm.h5) | `thermal/water-continuum/` | 1.20 |
| [H2O-H2O-8000-14000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/H2O-H2O-8000-14000nm.h5) | `thermal/water-continuum/` | 0.35 |
| [H2O-dry_air-3125-8000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/H2O-dry_air-3125-8000nm.h5) | `thermal/water-continuum/` | 0.76 |
| [H2O-dry_air-8000-14000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/H2O-dry_air-8000-14000nm.h5) | `thermal/water-continuum/` | 0.34 |
| [N2O-3125-8000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/N2O-3125-8000nm.h5) | `thermal/gas-absorption/` | 642.59 |
| [N2O-8000-14000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/N2O-8000-14000nm.h5) | `thermal/gas-absorption/` | 54.27 |
| [NO2-3125-8000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/NO2-3125-8000nm.h5) | `thermal/gas-absorption/` | 384.76 |
| [NO2-8000-14000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/NO2-8000-14000nm.h5) | `thermal/gas-absorption/` | 169.93 |
| [O2-3125-8000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/O2-3125-8000nm.h5) | `thermal/gas-absorption/` | 55.08 |
| [O2-8000-14000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/O2-8000-14000nm.h5) | `thermal/gas-absorption/` | 0.51 |
| [O3-3125-8000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/O3-3125-8000nm.h5) | `thermal/gas-absorption/` | 698.40 |
| [O3-8000-14000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/O3-8000-14000nm.h5) | `thermal/gas-absorption/` | 784.46 |
| [SO2-3125-8000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/SO2-3125-8000nm.h5) | `thermal/gas-absorption/` | 101.63 |
| [SO2-8000-14000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/SO2-8000-14000nm.h5) | `thermal/gas-absorption/` | 56.69 |
| [Rayleigh-3125-8000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/Rayleigh-3125-8000nm.h5) | `thermal/gas-scattering/` | 0.13 |
| [Rayleigh-8000-14000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/Rayleigh-8000-14000nm.h5) | `thermal/gas-scattering/` | 0.15 |
| [black-carbon-3125-8000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/black-carbon-3125-8000nm.h5) | `thermal/aerosol/` | 0.22 |
| [black-carbon-8000-14000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/black-carbon-8000-14000nm.h5) | `thermal/aerosol/` | 0.19 |
| [mineral-dust-3125-8000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/mineral-dust-3125-8000nm.h5) | `thermal/aerosol/` | 0.09 |
| [mineral-dust-8000-14000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/mineral-dust-8000-14000nm.h5) | `thermal/aerosol/` | 0.09 |
| [sea-salt-3125-8000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/sea-salt-3125-8000nm.h5) | `thermal/aerosol/` | 2.72 |
| [sea-salt-8000-14000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/sea-salt-8000-14000nm.h5) | `thermal/aerosol/` | 1.49 |
| [water-soluble-3125-8000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/water-soluble-3125-8000nm.h5) | `thermal/aerosol/` | 2.07 |
| [water-soluble-8000-14000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/water-soluble-8000-14000nm.h5) | `thermal/aerosol/` | 1.97 |
| [liquid-water-3125-8000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/liquid-water-3125-8000nm.h5) | `thermal/liquid-cloud/` | 16.42 |
| [liquid-water-8000-14000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/liquid-water-8000-14000nm.h5) | `thermal/liquid-cloud/` | 16.21 |
| [baum-v3.6-3125-8000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/baum-v3.6-3125-8000nm.h5) | `thermal/ice-cloud/` | 30.83 |
| [baum-v3.6-8000-14000nm.h5](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/baum-v3.6-8000-14000nm.h5) | `thermal/ice-cloud/` | 35.00 |

