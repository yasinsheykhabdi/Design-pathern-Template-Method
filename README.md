<div align="center">

<!-- Cosmic Dark Header Banner -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:050814,50:0F172A,100:1D4ED8&height=220&section=header&text=Template%20Method%20in%20C%2B%2B&fontSize=42&fontColor=F8FAFC&fontAlignY=38&desc=Interactive%20Cosmic%20Dark%20Bento%20Presentation%20%26%20Live%20Canvas%20Simulators&descAlignY=60&descSize=15&animation=fadeIn" alt="Template Method in C++ Header" />

<!-- Animated Typing Subtitle -->
<a href="https://yasinsheykhabdi.github.io/template-method/">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=17&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=720&lines=Behavioral+Design+Pattern+in+Modern+C%2B%2B;Live+HTML5+Canvas+Simulations%3A+Game+AI+%26+EEG%2FSatellite+Pipeline;Non-Virtual+Interface+(NVI)+%26+Hollywood+Principle;Optimized+for+Google+Chrome+%26+Chromium+Browsers" alt="Typing SVG" />
</a>

<br />

<!-- Primary Action CTA & Tech Badges -->
<p>
  <a href="https://yasinsheykhabdi.github.io/template-method/">
    <img src="https://img.shields.io/badge/LIVE_DEMO-Open_Presentation_↗-38BDF8?style=for-the-badge&logo=googlechrome&logoColor=050814" alt="Live Demo" />
  </a>
  <a href="https://github.com/yasinsheykhabdi">
    <img src="https://img.shields.io/badge/GitHub-yasinsheykhabdi-0F172A?style=for-the-badge&logo=github&logoColor=F8FAFC" alt="GitHub Profile" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/C%2B%2B-17%2F20-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Pattern-Behavioral_(GoF)-818CF8?style=flat-square" alt="Behavioral Pattern" />
  <img src="https://img.shields.io/badge/UI-Cosmic_Dark_Bento-0B1120?style=flat-square" alt="Cosmic Dark Bento" />
  <img src="https://img.shields.io/badge/Engine-HTML5_Canvas_%2B_Vanilla_JS-F59E0B?style=flat-square&logo=html5&logoColor=white" alt="HTML5 Canvas" />
</p>

</div>

---

## 🌌 Bento Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎮 Live Game AI Arena</h3>
      Real-time <b>HTML5 Canvas</b> simulation executing <code>OrcAI</code> and <code>ElfAI</code> turns step-by-step alongside synchronized C++ code highlighting—complete with resource orbs, structure building, attacks, and toggleable <b>Hook</b> defense shields.
    </td>
    <td width="50%" valign="top">
      <h3>📡 Scientific Signal Pipeline</h3>
      Interactive oscilloscope processing <b>Satellite Telemetry (CSV)</b> and <b>Brainwave (EEG)</b> data. Toggle the noise-reduction <b>Hook</b> live to watch the laser scanner denoise the waveform before anomaly detection.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>⚙️ Deep C++ Anatomy</h3>
      Interactive code inspector breaking down <b>Non-Virtual Interface (NVI)</b>, pure virtual steps (<code>= 0</code>), <code>protected</code> encapsulation, optional <code>Hook</code> methods, virtual destructors, and the classic <code>template</code> keyword trap.
    </td>
    <td width="50%" valign="top">
      <h3>✨ Cosmic Bento Experience</h3>
      Built as a single-file, zero-clipping <code>100dvh</code> web deck featuring glassmorphic cards, mouse spotlight borders, hardware wireframes, compiler-style transitions, and presenter tools.
    </td>
  </tr>
</table>

---

## 🧠 Architecture at a Glance

> **Hollywood Principle:** *"Don't call us, we'll call you."* — The base class locks the algorithm skeleton and invokes subclass overrides at exact extension points.

```mermaid
classDiagram
    class AbstractClass {
        +templateMethod() void
        +~AbstractClass()*
        #fixedStep() void
        #primitiveStep()* void
        #hookMethod() bool
    }
    class ConcreteClassA {
        #primitiveStep() void
    }
    class ConcreteClassB {
        #primitiveStep() void
        #hookMethod() bool
    }
    AbstractClass <|-- ConcreteClassA : inherits
    AbstractClass <|-- ConcreteClassB : inherits
