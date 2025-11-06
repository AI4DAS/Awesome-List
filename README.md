# Awesome Earthquake & DAS Resources
> A curated list of open-source tools, repositories, and academic papers for Seismology, Microseismics, and Distributed Acoustic Sensing (DAS) research.  
> 地震学、微地震、分布式声学传感（DAS）领域的开源工具、仓库和学术论文精选列表。

## 📖 Introduction
This repository collects high-quality open-source resources and corresponding papers in seismology and DAS fields, focusing on **reproducible research** and **practical tools**.  
All resources are classified by research direction for easy search and use. Contributions are welcome!

## 🔍 Classification & Resources
### 1. Distributed Acoustic Sensing (DAS)
| Resource Name | GitHub Repository | Corresponding Paper | Key Function | Keywords |
|---------------|-------------------|---------------------|--------------|----------|
| DASPy | [daspy/daspy](https://github.com/daspy/daspy) | [10.1029/2022GL099838](https://doi.org/10.1029/2022GL099838) | DAS data processing, denoising, visualization | DAS, Denoising, Data Visualization |
| PyDAS | [uwoseis/pydas](https://github.com/uwoseis/pydas) | [10.1190/geo2021-0287.1](https://doi.org/10.1190/geo2021-0287.1) | DAS signal extraction, event detection | DAS, Event Detection, Signal Processing |
| Your DAS Project | [wuw584/das-ai-pipeline](https://github.com/wuw584/das-ai-pipeline) | [Your Paper DOI/Link] | AI-driven DAS microseismic detection | DAS, AI, Microseismic Detection |

### 2. Seismic Data Processing (地震数据处理)
| Resource Name | GitHub Repository | Corresponding Paper | Key Function | Keywords |
|---------------|-------------------|---------------------|--------------|----------|
| ObsPy | [obspy/obspy](https://github.com/obspy/obspy) | [10.1785/0220100309](https://doi.org/10.1785/0220100309) | Seismic data loading, filtering, inversion | Seismology, Data Processing, Inversion |
| SeisComP | [gempa GmbH/seiscomp](https://github.com/gempa GmbH/seiscomp) | [10.1785/0120110096](https://doi.org/10.1785/0120110096) | Seismic monitoring, real-time alert | Seismic Monitoring, Real-time Alert |

### 3. Microseismic Detection (微地震检测)
| Resource Name | GitHub Repository | Corresponding Paper | Key Function | Keywords |
|---------------|-------------------|---------------------|--------------|----------|
| PhaseNet | [AI4EPS/PhaseNet](https://github.com/AI4EPS/PhaseNet) | [10.1038/s41467-019-13569-1](https://doi.org/10.1038/s41467-019-13569-1) | Seismic phase picking with deep learning | Microseismic, Deep Learning, Phase Picking |
| EQTransformer | [saeedmubarak/EQTransformer](https://github.com/saeedmubarak/EQTransformer) | [10.1029/2019GL085878](https://doi.org/10.1029/2019GL085878) | Earthquake detection, localization | Microseismic, Localization, Transformer |

### 4. AI for Seismology (AI+地震学)
| Resource Name | GitHub Repository | Corresponding Paper | Key Function | Keywords |
|---------------|-------------------|---------------------|--------------|----------|
| SeisBench | [earthquake-modeling/seisbench](https://github.com/earthquake-modeling/seisbench) | [10.1038/s41597-022-01743-4](https://doi.org/10.1038/s41597-022-01743-4) | Seismic AI model zoo, dataset | AI, Seismology, Model Zoo |
| DeepSeismic | [deepseismic/deepseismic](https://github.com/deepseismic/deepseismic) | [10.1109/TGRS.2023.3289345](https://doi.org/10.1109/TGRS.2023.3289345) | Seismic inversion with CNN | Deep Learning, Inversion, CNN |

### 5. Seismic Monitoring Systems (地震监测系统)
| Resource Name | GitHub Repository | Corresponding Paper | Key Function | Keywords |
|---------------|-------------------|---------------------|--------------|----------|
| SeedLink | [iris-edu/seedlink](https://github.com/iris-edu/seedlink) | [10.1785/0220020076](https://doi.org/10.1785/0220020076) | Seismic data transmission | Data Transmission, Monitoring System |
| DAS Monitoring Toolkit | [your-org/das-monitor](https://github.com/your-org/das-monitor) | [Your Paper Link] | DAS real-time monitoring pipeline | DAS, Real-time Monitoring |

### 6. Data Sets (数据集)
| Dataset Name | Download Link | Corresponding Paper | Data Type | Keywords |
|--------------|---------------|---------------------|-----------|----------|
| DAS Microseismic Dataset | [SUSTech DAS Dataset](https://data.sustech.edu.cn/das-microseismic) | [10.xxxx/xxx](https://doi.org/xxxx) | DAS raw data, labeled events | DAS, Microseismic, Labeled Data |
| Global Seismic Dataset | [IRIS DMC](https://ds.iris.edu/ds/) | - | Global seismic data | Seismology, Public Dataset |

## 📝 How to Contribute
If you know any high-quality resources (open-source repositories + corresponding papers) that should be included, please feel free to:
1. Fork this repository;
2. Add your resource to the corresponding category in `README.md` (follow the existing table format);
3. Create a Pull Request (PR) with a brief description of the resource.

For details, see [CONTRIBUTING.md](CONTRIBUTING.md).

## 📄 License
This repository is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Maintainer
- Zemin Wu (吴泽敏) | [GitHub](https://github.com/wuw584) | [Email](mailto:zeminwu@sustech.edu.cn)
- Research Field: DAS + AI for Geophysics | M.S. @ SUSTech

Last updated: $(date +"%Y-%m-%d")