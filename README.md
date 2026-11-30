# LESS Atmospheric Optics Database 0.2.0

[中文说明](#中文说明) · [各文件放在哪里 / File locations](https://github.com/jianboqi/less-res/blob/main/FILES.md) · [在线覆盖图 / Online coverage](https://jianboqi.github.io/less-res/)

This release provides the optical properties of atmospheric gases, aerosols, liquid-water clouds, and ice clouds for simulations with LESS. The database version is independent of the LESS software version.

| Library | Vacuum wavelengths | Contents |
| --- | --- | --- |
| Shortwave | 0.25–3.125 µm | Gas absorption, collision-induced absorption (CIA), Rayleigh scattering, aerosols, and liquid and ice cloud optics |
| Thermal infrared | 3.125–14 µm | Gas absorption, CIA, water-vapor continuum absorption, Rayleigh scattering, aerosols, and liquid and ice cloud optics |

## 1. Download tables automatically

Use `pip install less3d` to install LESS with its table-reading and download dependencies.
The examples below require a LESS version with the `data_dir` parameter.
Create your atmosphere and run the simulation from your project folder.
LESS uses verified local tables first and downloads the missing tables needed by the simulation.

~~~python
from less.atmosphere.coupled import Atmosphere3D

air = Atmosphere3D.standard(
    "us76", absorption_database=["O3"],
    include_rayleigh=True, aerosol="sea_salt", aot550=0.15,
    aerosol_relative_humidity_percent=80,
    interface_altitudes_m=(0., 1000., 2000., 4000., 8000., 16000., 25000.,
                           40000., 60000., 80000.),
)
~~~

Attach `air` to `less.Illumination(source=less.Sun(zenith=30), atmosphere=air)`
and run an optical sensor, for example with bands at 450, 550 and 625 nm.
`absorption_database` selects gas absorption, `include_rayleigh` enables
molecular scattering and `aot550` sets the amount of aerosol. For a
`ThermalImager`, select the official thermal gas, CIA and water-continuum
tables with `absorption_database="thermal"`. Supply the trace gas abundances
for the scene. The thermal and cloud examples give the complete setup.
[English tutorial](https://lessrt.org/less3-doc/en/16-illumination-and-atmosphere.html)

## 2. Download manually or prepare a complete library

Click the filenames under **Assets** on the release page. Keep the original names.
Put the H5 files in the matching library folder. For example:

~~~text
data/
└── atmospheric-optics-database/
    ├── shortwave/
    │   └── shortwave_gas_absorption_O3.h5
    └── thermal/
        └── thermal_gas_absorption_O3-8000-14000nm.h5
~~~

LESS also accepts the component subdirectories used by automatic downloads.
The file list identifies each asset's library and provides its SHA-256 checksum.
The catalog already ships with LESS. If the tables are on another drive, pass
the parent data folder, such as `data_dir="D:/LESS/data"`, to `Atmosphere3D`
and to the cloud optical table functions.
[Data release](https://github.com/jianboqi/less-res/releases/tag/atmospheric-optics-v0.2.0) · [File list](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.2.0/assets.json)

For offline work, download all tables for one library and copy the resulting
directory to your offline project. Use `library="thermal"` for thermal or omit
`library` for both. The shortwave library takes about 3.94 GB and the thermal
library about 7.08 GB.

~~~python
from less.atmosphere import download_optics_data

download_optics_data(data_dir="data", library="shortwave")
~~~

## Coverage and sources

The release includes an [interactive wavelength coverage chart](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.2.0/wavelength-coverage.html). Open the HTML file and select a component to see its sources, supported conditions, and gaps.

- Shortwave gas absorption uses HITRAN line parameters and experimental spectra, with attributed supplements where needed. Some near-infrared ozone wavelengths lack a measured total cross section. The chart and shortwave manifest describe the affected range.
- Thermal gas absorption uses HITRAN and the MT_CKD water-vapor continuum. The combined calculation passed the stated tolerances in 218 spectral windows with six standard atmospheres. Cold CIA data are incomplete near 3.39 and 5 µm. A request affected by a documented omission reports the missing term.
- Aerosol optics use OPAC and GADS inputs. Thermal sea salt and water-soluble aerosol use tabulated humidities. The thermal mineral-dust files are included for reference; thermal LESS simulations currently do not select them by name.
- Liquid-water cloud optics use Mie calculations and published refractive indices, including Rowe and Hale–Querry. Some shortwave data are unavailable below 0.667 µm for the coldest states. Thermal calculations use the tabulated temperatures and droplet radii. Some temperature interpolation cases exceed the stated tolerance.
- Ice-cloud optics use Baum v3.6. Use the tabulated wavelengths, habits, and effective diameters for thermal simulations. Some interpolation cases and weak absorption are limited by the source data.

Please cite the original sources listed in the manifests and H5 metadata when using these data.

## 中文说明

短波覆盖 **0.25–3.125 µm**，热红外覆盖 **3.125–14 µm**。数据库版本 **0.2.0**
独立于 LESS 软件版本。

### 1. 自动下载

用 `pip install less3d` 安装 LESS 和读表依赖。下面的示例适用于提供
`data_dir` 参数的 LESS 版本。从项目目录运行模拟，LESS 会先校验并读取本地光学表，
只下载所选气体、粒子和波段缺少的文件。

~~~python
from less.atmosphere.coupled import Atmosphere3D

air = Atmosphere3D.standard(
    "us76", absorption_database=["O3"],
    include_rayleigh=True, aerosol="sea_salt", aot550=0.15,
    aerosol_relative_humidity_percent=80,
    interface_altitudes_m=(0., 1000., 2000., 4000., 8000., 16000., 25000.,
                           40000., 60000., 80000.),
)
~~~

将 `air` 传入 `less.Illumination(source=less.Sun(zenith=30), atmosphere=air)`，
即可配合可见光传感器使用，例如选择 450、550 和 625 nm。气体吸收由
`absorption_database` 选择，分子散射由 `include_rayleigh` 启用，`aot550` 设置
气溶胶含量。使用 `ThermalImager` 时，`absorption_database="thermal"` 选择官方热红外
气体、碰撞诱导吸收和水汽连续吸收表，再设置场景所需的痕量气体丰度。完整影像和三维云
示例见教程。[中文教程](https://lessrt.org/less3-doc/zh/16-illumination-and-atmosphere.html)

### 2. 手动下载与离线使用

在发布页底部 **Assets** 列表中点文件名下载。保留原名，把 `shortwave_gas_absorption_O3.h5` 放入
`data/atmospheric-optics-database/shortwave/`，把 `thermal_gas_absorption_O3-8000-14000nm.h5` 放入
`data/atmospheric-optics-database/thermal/`。每个文件所属分库都可以在文件清单里查到。
清单随 LESS 安装。表放到其他盘时，在大气模型和云光学表函数里都设置
`data_dir="D:/LESS/data"`。[发布页](https://github.com/jianboqi/less-res/releases/tag/atmospheric-optics-v0.2.0) · [文件清单](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.2.0/assets.json)

整库离线使用时，在联网机器运行下方代码，然后复制生成的目录。短波约 3.94 GB，
热红外约 7.08 GB。只下载热红外时用 `library="thermal"`，下载两套库时省略 `library`。

~~~python
from less.atmosphere import download_optics_data

download_optics_data(data_dir="data", library="shortwave")
~~~

### 3. 波长覆盖及数据来源

波长覆盖图列出各组分的来源、适用条件和缺口。恰好 8 µm 使用热红外上段，
跨 8 µm 的响应读取两段。热红外矿尘文件可供查阅。模拟冰云时使用 Baum v3.6 源节点。
使用数据时请引用清单和 H5 中所列的原始来源。
[下载交互式覆盖图](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.2.0/wavelength-coverage.html)
