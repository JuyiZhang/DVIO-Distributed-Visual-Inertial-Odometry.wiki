You will need to accomplish the following tasks
1. Compile the C++ plugin (optional)
2. Compile the Unity Application for Hololens
3. Setup Python Environment
4. Run Python Application

# Compile the C++ plugin

**IMPORTANT NOTE: This step is optional and there is already precompiled version in the unity code**

To compile the C++ plugin, use Visual Studio

1. Head to `./Data Collection/Plugin` and open HL2UnityPlugin.sln

(The version for the visual studio used in the final product is Visual Studio 2019 (v142))

2. Build using **Release, ARM64** config

3. In folder `./Data Collection/Plugin/ARM64/Release/HL2UnityPlugin/`, copy `HL2UnityPlugin.dll` and `HL2UnityPlugin.winmd` to `./Data Collection/DVIO/Assets/Plugins/WSA/ARM64`

# Compile the Unity Application