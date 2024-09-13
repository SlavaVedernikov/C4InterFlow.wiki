[Home](https://github.com/SlavaVedernikov/C4InterFlow/wiki) &nbsp;
[CLI](https://github.com/SlavaVedernikov/C4InterFlow/wiki/Command-Line-Interface-(CLI)) &nbsp;
[Samples](https://github.com/SlavaVedernikov/C4InterFlow/wiki/Samples) &nbsp;
Q&A &nbsp;
[How‐to guides](https://github.com/SlavaVedernikov/C4InterFlow/wiki/How%E2%80%90to-guides) &nbsp;
[Quick‐starts](https://github.com/SlavaVedernikov/C4InterFlow/wiki/Quick%E2%80%90starts) &nbsp;
[Tutorials](https://github.com/SlavaVedernikov/C4InterFlow/wiki/Tutorials)

---

**Can C4InterFlow be use to document only the Software Systems written in C#?**
--- 
The short answer is **No**.  
 
C4InterFlow itself is written in C#, but you can write Architecture as Code (AaC) in **YAML** (or **JSON**), describing Software Systems written in **any programming languages**. 

With a bit of configuration you can however generate a complete AaC in **C#** or in **YAML** for Software Systems that are written in C#. Doing so will ensure that AaC can be automatically updated every time your Software System changes. See [dotnet.eShop Sample](https://github.com/SlavaVedernikov/C4InterFlow/tree/master/Samples/dotnet.eShop) for more details.  
 
With some extra effort, you could also generate AaC from the source code in **any programming language**.  

Then you can use [Command Line Interface (CLI)](https://github.com/SlavaVedernikov/C4InterFlow/wiki/Command-Line-Interface-(CLI)) to generate C4 Model Architecture Diagrams from AaC for any **Scope** and of different **Levels of Detail**.