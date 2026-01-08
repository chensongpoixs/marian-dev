**Marian**
======

[![Ubuntu](https://github.com/marian-nmt/marian-dev/actions/workflows/ubuntu.yml/badge.svg)](https://github.com/marian-nmt/marian-dev/actions/workflows/ubuntu.yml)
[![Windows](https://github.com/marian-nmt/marian-dev/actions/workflows/windows.yml/badge.svg)](https://github.com/marian-nmt/marian-dev/actions/workflows/windows.yml)
[![MacOS](https://github.com/marian-nmt/marian-dev/actions/workflows/macos.yml/badge.svg)](https://github.com/marian-nmt/marian-dev/actions/workflows/macos.yml)
[![最新版本](https://img.shields.io/github/release/marian-nmt/marian.svg?label=release)](https://github.com/marian-nmt/marian/releases)
[![许可证：MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE.md)
[![Twitter](https://img.shields.io/twitter/follow/marian_nmt.svg?style=social)](https://twitter.com/intent/follow?screen_name=marian_nmt)

*Marian* 是一个高效的神经机器翻译框架，采用纯 C++ 编写，具有最少的依赖项。

命名旨在纪念波兰数学家和密码学家 Marian Rejewski。

主要特性：

-   高效的纯 C++ 实现
-   快速的多 GPU 训练和 GPU/CPU 翻译
-   最先进的 NMT 架构：深度 RNN 和 Transformer
-   宽松的开源许可证（MIT）
-   [更多细节...](https://marian-nmt.github.io/features)

如使用本项目，请引用：

Marcin Junczys-Dowmunt, Roman Grundkiewicz, Tomasz Dwojak, Hieu Hoang, Kenneth
Heafield, Tom Neckermann, Frank Seide, Ulrich Germann, Alham Fikri Aji, Nikolay
Bogoychev, André F. T. Martins, Alexandra Birch (2018). Marian: Fast Neural
Machine Translation in C++ (http://www.aclweb.org/anthology/P18-4020)

    @InProceedings{mariannmt,
        title     = {Marian: Fast Neural Machine Translation in {C++}},
        author    = {Junczys-Dowmunt, Marcin and Grundkiewicz, Roman and
                     Dwojak, Tomasz and Hoang, Hieu and Heafield, Kenneth and
                     Neckermann, Tom and Seide, Frank and Germann, Ulrich and
                     Fikri Aji, Alham and Bogoychev, Nikolay and
                     Martins, Andr\'{e} F. T. and Birch, Alexandra},
        booktitle = {Proceedings of ACL 2018, System Demonstrations},
        pages     = {116--121},
        publisher = {Association for Computational Linguistics},
        year      = {2018},
        month     = {July},
        address   = {Melbourne, Australia},
        url       = {http://www.aclweb.org/anthology/P18-4020}
    }

## Amun

与 Marian 和 Nematus 兼容的、用于 RNN 模型的手写解码器已被 Marian 解码器取代。其代码可在单独的代码库中找到：https://github.com/marian-nmt/amun

## 网站

更多信息请访问：https://marian-nmt.github.io

-   [快速开始](https://marian-nmt.github.io/quickstart)
-   [安装和使用文档](https://marian-nmt.github.io/docs)
-   [使用示例](https://marian-nmt.github.io/examples)

## 致谢

Marian 的开发获得了欧盟《地平线2020研究与创新计划》的资助，资助协议编号分别为
688139 ([SUMMA](http://www.summa-project.eu); 2016-2019),
645487 ([Modern MT](http://www.modernmt.eu); 2015-2017),
644333 ([TraMOOC](http://tramooc.eu/); 2015-2017),
644402 ([HiML](http://www.himl.eu/); 2015-2017),
825303 ([Bergamot](https://browser.mt/); 2019-2021),
以及欧盟互联欧洲基金项目
2019-EU-IA-0045 ([User-focused Marian](https://marian-project.eu); 2020-2022)。
此外，还获得了亚马逊学术研究奖项计划、世界知识产权组织的支持，并部分基于美国国家情报总监办公室（ODNI）和情报高级研究计划局（IARPA）通过合同 #FA8650-17-C-9117 支持的工作。

本软件包含由 NVIDIA Corporation 提供的源代码。
