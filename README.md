# LESS Atmospheric Optics Database 0.1.0

[中文说明](#中文说明)

This release provides the optical properties of atmospheric gases, aerosols, liquid-water clouds, and ice clouds for simulations with LESS. The database version is independent of the LESS software version.

| Library | Vacuum wavelengths | Contents |
| --- | --- | --- |
| Shortwave | 0.25–3.125 µm | Gas absorption, collision-induced absorption (CIA), Rayleigh scattering, aerosols, and liquid and ice cloud optics |
| Thermal infrared | 3.125–14 µm | Gas absorption, CIA, water-vapor continuum absorption, Rayleigh scattering, aerosols, and liquid and ice cloud optics |

## Get the data

Download the files you need from the [0.1.0 release](https://github.com/jianboqi/less-res/releases/tag/atmospheric-optics-v0.1.0). The [file list](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/assets.json) gives install paths, sizes and SHA-256 checksums. Install the manifests and the H5 files you need with this layout:

```text
atmospheric-optics-database/
├── manifest.json
├── shortwave/
│   └── manifest.json
└── thermal/
    └── manifest.json
```

Save [the database manifest](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/manifest.json) at the root, [the shortwave manifest](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/shortwave-manifest.json) as `shortwave/manifest.json`, and [the thermal manifest](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/thermal-manifest.json) as `thermal/manifest.json`. The H5 paths in the file list are relative to the root. For thermal gas absorption, pass the root or its `thermal/` directory to `Atmosphere3D(absorption_database=...)`. For manually installed shortwave gases, pass the root or its `shortwave/` directory as `gas_database` and select the gas names in `absorption_database`.

The thermal library uses 3.125–8 and 8–14 µm shards. A wavelength of exactly 8 µm uses the upper shard. A sensor response spanning 8 µm uses both. Shortwave liquid-water optics use two shards with a boundary at 0.9 µm.

To use this release as a download mirror, set `LESS_ATMOSPHERE_MIRROR` to `https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0`. LESS checks local files and its cache first. Files already retrieved can be reused with `LESS_ATMOSPHERE_OFFLINE=1`. For older LESS releases, set the mirror explicitly to use the new download address. Thermal simulations that read the database require a LESS build with thermal `Atmosphere3D` support.

## Coverage and sources

The release includes an [interactive wavelength coverage chart](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/wavelength-coverage.html). Open the HTML file and select a component to see its sources, supported conditions, and gaps.

- Shortwave gas absorption uses HITRAN line parameters and experimental spectra, with attributed supplements where needed. Some near-infrared ozone wavelengths lack a measured total cross section. The chart and shortwave manifest describe the affected range.
- Thermal gas absorption uses HITRAN and the MT_CKD water-vapor continuum. The combined calculation passed the stated tolerances in 218 spectral windows with six standard atmospheres. Cold CIA data are incomplete near 3.39 and 5 µm. A request affected by a documented omission reports the missing term.
- Aerosol optics use OPAC and GADS inputs. Thermal sea salt and water-soluble aerosol use tabulated humidities. The thermal mineral-dust files are included for reference; thermal LESS simulations currently do not select them by name.
- Liquid-water cloud optics use Mie calculations and published refractive indices, including Rowe and Hale–Querry. Some shortwave data are unavailable below 0.667 µm for the coldest states. Thermal calculations use the tabulated temperatures and droplet radii. Some temperature interpolation cases exceed the stated tolerance.
- Ice-cloud optics use Baum v3.6. Use the tabulated wavelengths, habits, and effective diameters for thermal simulations. Some interpolation cases and weak absorption are limited by the source data.

Please cite the original sources listed in the manifests and H5 metadata when using these data.

## 中文说明

本版提供 LESS 模拟所需的大气气体、气溶胶、液水云和冰云光学数据。数据版本 **0.1.0** 独立于 LESS 软件版本。短波覆盖 **0.25–3.125 µm**，热红外覆盖 **3.125–14 µm**。

从 [0.1.0 发布页](https://github.com/jianboqi/less-res/releases/tag/atmospheric-optics-v0.1.0) 下载所需文件。[资产清单](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/assets.json)列出相对于总目录的安装路径、大小与 SHA-256。在 `atmospheric-optics-database/` 下保存总清单 `manifest.json`，将两份分库清单分别保存为 `shortwave/manifest.json` 和 `thermal/manifest.json`。做热红外气体吸收时，可将总目录或 `thermal/` 传给 `Atmosphere3D(absorption_database=...)`。使用本地短波气体数据时，将总目录或 `shortwave/` 传给 `gas_database`，并在 `absorption_database` 指定气体名称。短波液水云在 0.9 µm 分片。热红外在 8 µm 分片，恰好 8 µm 读上片，跨界的传感器响应读两片。

打开[波长覆盖图](https://github.com/jianboqi/less-res/releases/download/atmospheric-optics-v0.1.0/wavelength-coverage.html)，点开各组分可查看来源、适用条件和缺口。热红外九种气体、碰撞诱导吸收和水汽连续吸收的合算通过六条标准廓线的 218 个窗口。约 3.39 和 5 µm 的冷态碰撞诱导吸收尚缺适用资料，受影响的请求会提示缺项。热红外海盐和水溶性粒子使用表列湿度，液水云使用表列温度和半径，冰云使用 Baum v3.6 源节点。热红外矿尘文件供参考，当前无法在 LESS 中按名称选择。

设置 `LESS_ATMOSPHERE_MIRROR` 可将本发布用作下载镜像。已缓存的文件可在 `LESS_ATMOSPHERE_OFFLINE=1` 下离线使用。旧版 LESS 请显式设置此镜像。热红外模拟需要支持热红外 `Atmosphere3D` 的 LESS 版本。使用数据时请引用清单和 H5 中所列的原始来源。

