# AR Visualization of CPU Architecture and Single-Bus Datapath Execution

<div align="center">

![Platform](https://img.shields.io/badge/Platform-Android-brightgreen?style=flat-square)
![Engine](https://img.shields.io/badge/Engine-Unity%202022%20LTS-blue?style=flat-square)
![AR Framework](https://img.shields.io/badge/AR-Vuforia-orange?style=flat-square)
![Language](https://img.shields.io/badge/Language-C%23-purple?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-success?style=flat-square)

**An interactive Augmented Reality system for understanding CPU architecture through spatial, temporal visualization of instruction execution and datapath behavior.**

[📥 Download Resources](#-downloads) • [🚀 Quick Start](#-getting-started) • [📖 Documentation](#-documentation) • [🎓 Learn More](#-educational-value)

</div>

---

An interactive **Augmented Reality (AR)** application for visualizing CPU architecture and instruction execution on Android devices. This educational system enables learners to understand internal CPU operations through spatial, temporal, and interactive visualization of the fetch-decode-execute cycle and micro-operation-level datapath execution.

## 🎯 Overview

This project presents an AR-based visualization system that overcomes limitations of traditional static textbook diagrams by enabling interactive, three-dimensional exploration of CPU internals. Users can visualize CPU components, instruction stages, and datapath behavior in real-time using marker-based augmented reality tracking.

## ✨ Key Features

### Part 1: Conceptual CPU Architecture Visualization
- **Interactive Fetch-Decode-Execute Cycle**: Step-by-step visualization of instruction processing stages
- **Component Highlighting**: Clear glow-based highlighting of active CPU components (registers, ALU, memory, control unit)
- **Beginner-Friendly Design**: Simplified block-level visualization for foundational understanding
- **No Visual Clutter**: Uses glow effects instead of complex diagrams for clarity

### Part 2: Single-Bus Datapath Execution Visualization
- **Theory-Accurate Datapath Model**: Implements authentic single-bus architecture with shared resource constraints
- **Micro-Operation Level Detail**: Visualizes data transfers at the micro-operation level
- **Control Signal Visualization**: Glow-based animation shows register transfers, bus usage, ALU operations, and memory access
- **Sequential Execution**: Coroutine-based timing ensures step-by-step execution with enforced single-bus correctness
- **Realistic Architecture**: Components include PC, MAR, MDR, IR, general-purpose registers, Y/Z intermediate registers, ALU, and memory

## 🛠️ Technology Stack

| Category | Tool/Technology | Purpose |
|----------|-----------------|---------|
| **Game Engine** | Unity 2022 LTS | 3D rendering and AR scene management |
| **AR SDK** | Vuforia Engine | Marker-based AR tracking |
| **Programming Language** | C# | Runtime scripting and control logic |
| **IDE** | Visual Studio | Script development and debugging |
| **UI Framework** | Unity World-Space Canvas | AR environment interaction |
| **Text Rendering** | TextMeshPro | High-quality text labels |
| **Mobile Platform** | Android | Application deployment |
| **Build Tools** | Android SDK & NDK | APK generation and device support |
| **Rendering Pipeline** | Built-in / URP | Graphics rendering |
| **Version Control** | Git | Source code management |

## 🏗️ System Architecture

The system is organized into four logical layers:

1. **AR Tracking Layer**: Handles marker detection and pose estimation using Vuforia
2. **Visualization Layer**: Contains the 3D CPU model with registers, ALU, memory, and datapath components
3. **Control and Execution Layer**: Manages instruction sequencing and datapath behavior using coroutines
4. **User Interface Layer**: World-space canvas providing control buttons for execution stages

### System Flow
```
Camera Input → Vuforia Tracking → Pose Estimation → 
3D CPU Model Rendering → User Interaction → 
Instruction Execution Logic → Datapath Visualization
```

## � Downloads

### Application & Resources
All project files, APKs, Unity packages, and documentation are available in our Google Drive:

**[📂 Access Project Files on Google Drive](https://drive.google.com/drive/folders/1kkPiKs77VO3xysZ2TVbmh0QiKFyehQG0?usp=sharing)**

**Available Downloads:**
- ✅ `adld.apk` - Ready-to-install Android application (48.4 MB)
- ✅ `ADLD.unitypackage` - Complete Unity project package (10.6 MB)
- ✅ `Assets_ADLD.zip` - All project assets and resources (142.1 MB)
- ✅ `Datapath_Visualizer.apk` - Alternative APK build (48.7 MB)
- ✅ Project documentation and reports

## �🚀 Getting Started


### ⚙️ Prerequisites
- Android device with **API level 24 or higher**
- Minimum **2GB RAM** recommended
- **Camera permission** enabled
- **Network connectivity** for initial setup (optional)
- Stable surface for marker placement

### 📱 Quick Installation (APK)

1. **Download APK** from the [Google Drive folder](https://drive.google.com/drive/folders/1kkPiKs77VO3xysZ2TVbmh0QiKFyehQG0?usp=sharing)
   - Download `adld.apk` (recommended) or `Datapath_Visualizer.apk`

2. **Transfer to Device**
   ```bash
   # Using adb (if installed)
   adb install adld.apk
   ```
   Or manually:
   - Copy APK file to Android device
   - Open file manager and tap the APK file
   - Follow on-screen installation prompts

3. **Enable Installation**
   - Go to Settings → Security → Unknown Sources
   - Toggle "Unknown Sources" to ON
   - Install the APK

4. **Launch Application**
   - Open app drawer and find "ADLD" or "Datapath Visualizer"
   - Tap to launch
   - Grant camera permission when prompted

### 💻 Build from Source

**Prerequisites:**
- Unity 2022 LTS (download from [unity.com](https://unity.com/download))
- Android SDK & NDK
- Visual Studio 2022 Community (C# IDE)
- Git

**Steps:**
```bash
# Clone repository
git clone https://github.com/Avi007-debug/AR-Visualization-of-CPU-Architecture.git
cd AR-Visualization-of-CPU-Architecture

# Open in Unity 2022 LTS
# File → Open Project → Select cloned folder

# Configure Vuforia
# Window → Vuforia → Vuforia Configuration
# Add your Vuforia API Key (get from vuforia.com)

# Build for Android
# File → Build Settings
# Select Android platform
# Build to Device or create APK
```

## 📖 Documentation

### Instruction Execution Flow

#### Example: ADD Instruction Execution

**Fetch Phase:**
```
Step 1: PCout → MARin
   └─ PC value sent to Memory Address Register
   
Step 2: PC + 4 → Z
   └─ PC incremented by 4 (next instruction address)
   
Step 3: Zout → PCin
   └─ Incremented value written back to PC
   
Step 4: Memory Read → MDR
   └─ Instruction fetched from memory into MDR
   
Step 5: MDRout → IRin
   └─ Instruction transferred to Instruction Register
```

**Execute Phase (ADD R0, R1, R2):**
```
Step 1: R0out → Yin
   └─ First operand from R0 to Y register
   
Step 2: R1out → ALU, Z
   └─ Second operand from R1 through ALU to Z
   
Step 3: Zout → R2in
   └─ Result from Z register back to R2
```

Each step is clearly highlighted with glow effects showing active components and data flow.

## ⚙️ Tips & Troubleshooting

### Common Issues

**Issue: Marker not detected**
- ✓ Ensure good lighting (not too bright, not too dark)
- ✓ Check marker quality (clear, high-contrast)
- ✓ Increase marker size or distance from camera
- ✓ Slow down marker presentation
- ✓ Clear camera lens

**Issue: Poor tracking/jittery display**
- ✓ Move device slowly and steadily
- ✓ Keep marker in center of screen
- ✓ Avoid harsh shadows on marker
- ✓ Restart application
- ✓ Close other running applications

**Issue: App crashes on launch**
- ✓ Ensure Android version is 7.0 (API 24) or higher
- ✓ Clear app cache: Settings → Apps → ADLD → Storage → Clear Cache
- ✓ Reinstall APK
- ✓ Check available storage space (min 200MB free)

**Issue: Buttons not responding**
- ✓ Ensure marker is properly detected
- ✓ Check touch screen is responsive
- ✓ Restart application
- ✓ Try using device in different orientation

### Performance Optimization

- Use device with minimum 2GB RAM for smooth operation
- Close background applications for better performance
- Reduce screen brightness for better battery life
- Keep device at room temperature
- Update to latest Android version when possible

### FAQ

**Q: Can I use any marker?**
A: No, the system requires a specific Vuforia image target. Use the provided marker image.

**Q: Does the app work offline?**
A: Yes, after initial setup. Vuforia tracking works without internet.

**Q: Can I run multiple instances?**
A: Not recommended - keep single instance for best performance.

**Q: Does it work on tablets?**
A: Yes, tablets with sufficient processing power work well (7"+ recommended).

## 📚 Advanced Usage

## 📋 Project Details

### Team Members
- **Avishkar More** (1RV24CY007)
- **Giri Vardhan Santhosh Kumar** (1RV24CY017)
- **Aarav Mehta** (1RV24CY002)
- **Monisha Sharma** (1RV24CY032)

### Guidance
- **Prof. Neethu S**, Assistant Professor, Department of CSE

### Institution
- RV College of Engineering, Bengaluru
- Department of Computer Science and Engineering (Cyber Security)
- Visvesvaraya Technological University (VTU), Belagavi

## 🎓 Educational Value

This system is designed for:
- **Beginner-level learners** in Computer Organization and Architecture courses
- **Visual learners** who benefit from spatial and interactive exploration
- **Students** struggling with abstract CPU concepts in textbooks
- **Educators** seeking engaging, interactive teaching aids

### Learning Benefits
- ✓ Overcome limitations of static 2D diagrams
- ✓ Develop clear mental models of CPU internals
- ✓ Understand micro-operation level execution
- ✓ Observe single-bus resource constraints
- ✓ Learn at your own pace with step-by-step control

## 🔧 Key Implementation Details

### Script Architecture

**Conceptual Instruction Cycle (Part-1):**
- `InstructionCycle.cs`: Controls stage sequencing and state reset
- `RegisterGlow.cs`: Manages register highlighting
- `ALUGlow.cs`: Controls ALU visualization
- `MemoryGlow.cs`: Visualizes memory access

**Datapath Execution (Part-2):**
- `BusGlow.cs`: Controls shared bus visualization
- `MuxGlow.cs`: Indicates ALU input selection
- `ConstantGlow.cs`: Activates PC increment logic
- **Coroutine-based Timing**: Ensures sequential execution with single-bus correctness

### Visualization Strategy
- **Glow-based Highlighting**: Active components use glowing materials
- **No Overlapping Signals**: Prevents visual clutter and maintains clarity
- **Sequential Control**: One micro-operation per clock cycle
- **Color Coding**: Consistent highlighting for different component types

## ⚠️ Limitations and Challenges

1. Managing multiple glow materials without affecting AR rendering performance
2. Synchronizing coroutine-based execution for proper micro-operation sequencing
3. Maintaining single-bus correctness by preventing simultaneous register outputs
4. Stable marker tracking under varying lighting and device movements
5. Limited instruction set support (extensible for future versions)
6. Balancing visual clarity with architectural detail to prevent cognitive overload

## � Advanced Usage

### Marker Setup for Deployment

**Print Marker:**
1. Download marker image from project files
2. Print on A4 or larger paper (A3 recommended for stable tracking)
3. Mount on firm surface
4. Ensure well-lit environment
5. Test tracking stability before deployment

**Digital Marker Display:**
1. Open marker image on computer/tablet
2. Keep brightness at 100%
3. Use matte display (avoid reflective screens)
4. Position stable and perpendicular to camera

### Extending the System

The modular architecture allows for extensions:

**Adding New Instructions:**
1. Modify `InstructionCycle.cs` to include new instruction types
2. Define micro-operation sequence in datapath execution
3. Create glow logic for new components if needed
4. Test with coroutine-based sequencing

**Adding New Components:**
1. Create 3D model in Unity
2. Add `RegisterGlow.cs` or `ComponentGlow.cs` scripts
3. Integrate with visualization layer
4. Update control logic for activation

**Custom Datapath Architectures:**
1. Duplicate and modify single-bus datapath
2. Update bus constraint logic
3. Reimplement execution sequence
4. Test for architectural correctness

## 🤝 Contributing

We welcome contributions! Here's how you can help:

### Getting Started with Development

1. **Fork the Repository**
   ```bash
   # Click Fork button on GitHub
   git clone https://github.com/YOUR-USERNAME/AR-Visualization-of-CPU-Architecture.git
   cd AR-Visualization-of-CPU-Architecture
   ```

2. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make Your Changes**
   - Follow existing code style (C# conventions)
   - Add comments for complex logic
   - Test thoroughly on Android device
   - Keep commits atomic and descriptive

4. **Submit Pull Request**
   ```bash
   git push origin feature/your-feature-name
   # Open PR on GitHub with detailed description
   ```

### Areas for Contribution

- 🎨 **UI/UX Improvements** - Better interface design
- 📚 **Extended Instruction Set** - More instruction types
- 🐛 **Bug Fixes** - Found an issue? Report it!
- 📖 **Documentation** - Help improve guides
- 🎓 **Educational Content** - Quiz modules, tutorials
- 🌍 **Localization** - Translate to other languages
- ⚡ **Performance** - Optimize rendering, tracking
- 🏗️ **Architecture** - New datapath designs

### Code Style Guidelines

```csharp
// Use meaningful variable names
private Color glowColor = Color.white;

// Add XML documentation
/// <summary>
/// Activates glow effect on specified component
/// </summary>
/// <param name="component">Target component</param>
public void ActivateGlow(GameObject component)
{
    // Implementation
}

// Follow C# naming conventions
private bool isExecuting;
public void ExecuteInstruction() { }
```

### Pull Request Process

1. Update documentation if changing functionality
2. Include test results on target Android device
3. Describe your changes clearly
4. Link related issues if applicable
5. Await review and address feedback

## 📊 Project Statistics

| Metric | Value |
|--------|-------|
| **Total Pages (Report)** | 24 |
| **Supported Instructions** | 4+ (extensible) |
| **Datapath Components** | 12+ |
| **Key Scripts** | 8+ |
| **Target Platform** | Android 7.0+ |
| **Development Time** | 2025-2026 |
| **Team Size** | 4 students |

## 🎓 Educational Standards

This project aligns with:
- **VTU Computer Science Curriculum** - Computer Organization & Architecture
- **ACM/IEEE CS Curriculum** - CO1 Architecture & Organization
- **Bloom's Taxonomy** - Levels: Understand, Apply, Analyze
- **Active Learning Principles** - Interactive, hands-on exploration
- **Accessibility Standards** - WCAG-compliant where applicable

## 🔐 Security & Privacy

- ✅ No personal data collection
- ✅ No internet connection required after setup
- ✅ No telemetry or tracking
- ✅ Open-source codebase
- ✅ MIT License (permissive)

## 📧 Support & Community

### Getting Help

**Having Issues?**
1. Check [Troubleshooting](#troubleshooting-tips--advanced-usage) section above
2. Search existing [GitHub Issues](https://github.com/Avi007-debug/AR-Visualization-of-CPU-Architecture/issues)
3. Review [FAQ](#faq) section
4. Open a new issue with detailed information

**Want to Contribute?**
- See [Contributing](#-contributing) section
- Fork the repository
- Submit pull requests with improvements
- Share your extensions and modifications

**Contact Information:**
- **Project Repository**: [AR-Visualization-of-CPU-Architecture](https://github.com/Avi007-debug/AR-Visualization-of-CPU-Architecture)
- **Issue Tracker**: GitHub Issues
- **Questions**: Open discussion forum on GitHub

---

## 📚 References

### Academic Citations

[1] R. Azuma, "A survey of augmented reality," *Presence: Teleoperators & Virtual Environments*, vol. 6, no. 4, pp. 355–385, 1997. [[Link](https://doi.org/10.1162/pres.1997.6.4.355)]

[2] M. Billinghurst, A. Clark, and G. Lee, "A survey of augmented reality," *Foundations and Trends in Human–Computer Interaction*, vol. 8, no. 2–3, pp. 73–272, 2015. [[Link](https://doi.org/10.1561/1100000049)]

[3] J. Bacca, S. Baldiris, R. Fabregat, and S. Graf, "Augmented reality trends in education: A systematic review," *Educational Technology & Society*, vol. 17, no. 4, pp. 133–149, 2014. [[Link](https://www.jstor.org/stable/jeductechsoci.17.4.133)]

[4] J. L. Hennessy and D. A. Patterson, *Computer Architecture: A Quantitative Approach*, 6th ed. San Mateo, CA, USA: Morgan Kaufmann, 2019. [[Link](https://www.elsevier.com/books/computer-architecture/hennessy/978-0-12-811905-1)]

[5] M. A. Holliday and D. E. Denning, "Visualization of computer architecture concepts," *IEEE Computer*, vol. 35, no. 6, pp. 68–75, Jun. 2002. [[Link](https://doi.org/10.1109/MC.2002.1016907)]

### Related Resources

- 🔗 [Vuforia Developer Documentation](https://developer.vuforia.com/)
- 🔗 [Unity Manual - AR Foundation](https://docs.unity3d.com/Manual/ARFoundation.html)
- 🔗 [Android Development Guide](https://developer.android.com/guide)
- 🔗 [Computer Architecture Learning Resources](https://en.wikipedia.org/wiki/Computer_architecture)
- 🔗 [VTU Curriculum](https://www.vtu.ac.in/)
- 🔗 [RV College of Engineering](https://www.rvce.edu.in/)

---

## 👥 Credits & Acknowledgments

### Project Team Members

| Name | ID | Role |
|------|-----|------|
| **Avishkar More** | 1RV24CY007 | Lead Developer, Architecture Design |
| **Giri Vardhan Santhosh Kumar** | 1RV24CY017 | AR Implementation, UI/UX |
| **Aarav Mehta** | 1RV24CY002 | Graphics & Visualization |
| **Monisha Sharma** | 1RV24CY032 | Documentation & Testing |

### Faculty Guidance
- **Prof. Neethu S** - Assistant Professor, Department of CSE - Project Advisor
- **Dr. Mrinal Moharir** - Program Coordinator, CSE (Cyber Security)

### Institution
- **RV College of Engineering**, Bengaluru - 560059
- **Department of Computer Science and Engineering**
- **Visvesvaraya Technological University (VTU)**, Belagavi
- **Affiliated with**: VTU, Belagavi (Autonomous Institution)

### Special Thanks
- Vuforia development community
- Unity community for exceptional tools and documentation
- All educators and students who provided valuable feedback
- Open-source community for inspiration

---

## 🌟 Project Impact & Significance

This project demonstrates the transformative power of augmented reality in education:

### Key Benefits Delivered
- ✅ Bridges the gap between abstract theory and visual practice
- ✅ Enhances spatial understanding of CPU internals
- ✅ Improves learner engagement through interactive exploration
- ✅ Provides accessible learning tool for diverse learning styles
- ✅ Serves as reference for AR-based educational applications

### Expected Learning Outcomes
- Students develop clear mental models of CPU operations
- Reduced cognitive load through progressive visualization
- Better retention of computer organization concepts
- Practical hands-on experience with AR technologies
- Solid foundation for future AR-based educational innovations

### Real-World Applications
- University computer organization courses
- Technical training programs
- Self-paced online learning platforms
- Educational technology research
- Corporate training systems

---

<div align="center">

### ⭐ Star This Project If It Was Helpful!

If you found this project useful for learning or teaching, please give it a star on GitHub. Your support motivates continued development and helps others discover this educational resource.

**[⭐ Star on GitHub](https://github.com/Avi007-debug/AR-Visualization-of-CPU-Architecture)**

---

[⬆ Back to Top](#ar-visualization-of-cpu-architecture-and-single-bus-datapath-execution)

</div>

---

## 📋 Project Metadata & Information

| Field | Details |
|-------|---------|
| **Repository Name** | AR-Visualization-of-CPU-Architecture |
| **Repository Owner** | Avi007-debug |
| **GitHub URL** | https://github.com/Avi007-debug/AR-Visualization-of-CPU-Architecture |
| **Current Branch** | `main` |
| **Default Branch** | `main` |
| **License Type** | MIT License |
| **Project Status** | ✅ Complete & Active |
| **Version Number** | 1.0.0 |
| **Release Date** | June 2026 |
| **Last Updated** | June 12, 2026 |
| **Target Platform** | Android 7.0 (API 24) and above |
| **Minimum Device RAM** | 2GB recommended |
| **Academic Year** | 2025-2026 |
| **Development Duration** | 1 Academic Year |
| **Team Size** | 4 Students (1 team) |
| **Repository Files** | LICENSE, README.md, Source Code |
| **Additional Resources** | Google Drive (24 PDF pages report + APK + Unity Package) |

---

## 🚀 Future Enhancements & Roadmap

### Short-term (v1.1)
- [ ] Extended instruction set (LOAD, STORE, MOV, logical operations)
- [ ] Control signal labels display during execution
- [ ] Numerical register value display
- [ ] Autoplay mode for continuous execution
- [ ] Improved UI/UX

### Medium-term (v1.2-1.3)
- [ ] Multi-architecture support (single-bus vs. pipelined)
- [ ] Interactive quiz modules
- [ ] Performance optimizations
- [ ] Advanced architecture features
- [ ] Localization support (multiple languages)

### Long-term (v2.0+)
- [ ] Modern CPU features (caching, speculation, out-of-order execution)
- [ ] Web-based visualization
- [ ] VR integration
- [ ] Machine learning-assisted learning paths
- [ ] Collaborative learning features

---

<div align="center">

**Made with ❤️ by Computer Science Students at RV College of Engineering**

Dedicated to making computer architecture education more accessible and engaging through innovative technology.

**Version 1.0.0** | **Last Updated**: June 12, 2026 | **Maintained by**: Project Team

---

*For questions, collaboration opportunities, or feedback, please contact us through GitHub or visit our [Google Drive for resources](https://drive.google.com/drive/folders/1kkPiKs77VO3xysZ2TVbmh0QiKFyehQG0?usp=sharing).*

</div>
