[readme.md](https://github.com/user-attachments/files/36845396/readme.md)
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
```

### Core C++ Blueprint

```cpp
class GameAI {
public:
    // Template Method (Non-Virtual Interface): locks execution order
    void takeTurn() {
        collectResources();
        buildStructures();
        buildUnits();
        if (shouldAttack()) attack(); // Hook decision
        else defendBase();
    }
    virtual ~GameAI() = default;

protected:
    void collectResources() { /* shared invariant step */ }
    virtual void buildStructures() = 0; // mandatory override
    virtual void buildUnits() = 0;      // mandatory override
    virtual bool shouldAttack() { return true; } // optional Hook
    virtual void attack() = 0;
    void defendBase() { /* fallback defense */ }
};
```

---

## 🗺️ Slide Roadmap

| # | Slide | Key Focus & Interactive Element |
| :---: | :--- | :--- |
| **01** | **Title & Overview** | Cosmic Bento hero, course metadata & GitHub showcase card |
| **02** | **Problem & Intuition** | Before/After comparison + interactive **Tea & Coffee** brewing Canvas |
| **03** | **UML & Hollywood Principle** | Hub-and-Spoke architecture & Inversion of Control |
| **04** | **C++ Anatomy** | Interactive inspector for `NVI`, `= 0`, `protected`, `Hook`, and `virtual ~Base()` |
| **05** | **Game Engine Demo** | Live 2D Canvas battle arena (`OrcAI` vs `ElfAI`) synced with C++ execution |
| **06** | **Science & Engineering Demo** | Live Oscilloscope pipeline (`Satellite CSV` & `EEG`) with noise-filter Hook |
| **07** | **C++ Trap & Real World** | `Template Method` vs C++ `template`, Unreal/Qt/GoogleTest & trade-offs |
| **08** | **Wrap-Up** | One-sentence takeaway, Q&A & GitHub showcase |

---

## ⌨️ Controls & Quick Start

Run the deck directly via [**GitHub Pages**](https://yasinsheykhabdi.github.io/template-method/) or open `index.html` locally in **Google Chrome / Chromium** for optimal rendering and animations.

| Shortcut | Action |
| :---: | :--- |
| `←` / `→` or `Space` | Navigate between slides |
| `F` | Toggle Fullscreen mode |
| `N` | Toggle Presenter Notes drawer |
| `B` | Toggle live cosmic C++ background canvas |

---

<details>
<summary><b>🇮🇷 معرفی کوتاه پروژه (فارسی)</b></summary>
<div dir="rtl" align="right">
<br />
این مخزن شامل فایل ارائه تعاملی و گرافیکی <b>الگوی طراحی Template Method در زبان ++C</b> است که برای درس <b>برنامه‌سازی پیشرفته</b> (استاد نیکعهد) در دانشکده مهندسی کامپیوتر دانشگاه تربیت دبیر شهید رجایی تهران طراحی شده است. علاوه بر بررسی ساختار شی‌ءگرا و نکات کلیدی ++C (مانند NVI، توابع مجازی خالص، Hook و مخرب مجازی)، دو شبیه‌ساز گرافیکی زنده برای <b>هوش مصنوعی بازی</b> و <b>پردازش سیگنال علمی</b> با HTML5 Canvas در ارائه پیاده‌سازی شده است.
</div>
</details>

---

<div align="center">

### 👨‍🎓 Author & Course Info

**Yasin Sheykh-Abdi** — Computer Engineering, *Shahid Rajaee Teacher Training University*  
Course: **Advanced Programming** · Instructor: **Prof. Nikahd**

<a href="https://github.com/yasinsheykhabdi">
  <img src="https://img.shields.io/badge/Explore_More_Projects-github.com%2Fyasinsheykhabdi-1E293B?style=for-the-badge&logo=github&logoColor=38BDF8" alt="Yasin Sheykh-Abdi GitHub" />
</a>

<!-- Cosmic Dark Footer Wave -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:1D4ED8,50:0F172A,100:050814&height=110&section=footer" alt="Footer" />

</div>
