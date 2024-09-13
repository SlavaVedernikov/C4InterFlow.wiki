[Home](https://github.com/SlavaVedernikov/C4InterFlow/wiki) &nbsp;
[CLI](https://github.com/SlavaVedernikov/C4InterFlow/wiki/Command-Line-Interface-(CLI)) &nbsp;
[Samples](https://github.com/SlavaVedernikov/C4InterFlow/wiki/Samples) &nbsp;
Q&A &nbsp;
[How‐to guides](https://github.com/SlavaVedernikov/C4InterFlow/wiki/How%E2%80%90to-guides) &nbsp;
[Quick‐starts](https://github.com/SlavaVedernikov/C4InterFlow/wiki/Quick%E2%80%90starts) &nbsp;
[Tutorials](https://github.com/SlavaVedernikov/C4InterFlow/wiki/Tutorials)

---

Can C4InterFlow be use to document only the Software Systems written in C#?
--- 
The short answer is **No**.  
 
C4InterFlow itself is written in C#, but you can write Architecture as Code (AaC) in **YAML** (or **JSON**), describing Software Systems written in **any programming languages**. 

With a bit of configuration you can however generate a complete AaC in **C#** or in **YAML** for Software Systems that are written in C#. Doing so will ensure that AaC can be automatically updated every time your Software System changes. See [dotnet.eShop Sample](https://github.com/SlavaVedernikov/C4InterFlow/tree/master/Samples/dotnet.eShop) for more details.  
 
With some extra effort, you could also generate AaC from the source code in **any programming language**.  

Then you can use [Command Line Interface (CLI)](https://github.com/SlavaVedernikov/C4InterFlow/wiki/Command-Line-Interface-(CLI)) to generate C4 Model Architecture Diagrams from AaC for any **Scope** and of different **Levels of Detail**.  

What languages can be used to express Application Architecture in C4InterFlow
---
You can use the following languages and notations:
- **YAML**
  - See the following samples:
    - [To-Do App](https://github.com/SlavaVedernikov/C4InterFlow/tree/master/Samples/ToDoApp/Architecture)
    - [E-Commerce Platform](https://github.com/SlavaVedernikov/C4InterFlow/tree/master/Samples/E-Commerce%20Platform/Yaml/Architecture/SoftwareSystems) 
    - [TraderX (YAML)](https://github.com/SlavaVedernikov/C4InterFlow/tree/master/Samples/TraderX/CSV/Architecture/Yaml)
    - [Internet Banking System (YAML)](https://github.com/SlavaVedernikov/C4InterFlow/tree/master/Samples/Internet%20Banking%20System/CSV/Architecture/Yaml)
    - [dotnet.eShop (YAML)](https://github.com/SlavaVedernikov/C4InterFlow/tree/master/Samples/dotnet.eShop/DotNetEShop/Yaml/SoftwareSystems)
- **JSON**
  - See the following samples
    - [TraderX (JSON)](https://github.com/SlavaVedernikov/C4InterFlow/tree/master/Samples/TraderX/CSV/Architecture/Json)
    - [Internet Banking System (JSON)](https://github.com/SlavaVedernikov/C4InterFlow/tree/master/Samples/Internet%20Banking%20System/CSV/Architecture/Json)
- **C#**
  - See the following sample:
    - [dotnet.eShop (C#)](https://github.com/SlavaVedernikov/C4InterFlow/tree/master/Samples/dotnet.eShop/DotNetEShop/SoftwareSystems)
- **CSV**
  - See the following samples:
    - [Internet Banking System (CSV Export)](https://github.com/SlavaVedernikov/C4InterFlow/tree/master/Samples/Internet%20Banking%20System/CSV/Architecture%20Catalogue%20-%20CSV%20Export)
    - [TraderX (CSV Export)](https://github.com/SlavaVedernikov/C4InterFlow/tree/master/Samples/TraderX/CSV/Architecture%20Catalogue%20-%20CSV%20Export)