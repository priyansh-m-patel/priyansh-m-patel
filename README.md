<!-- ═══════════════════════════════════════════════════════════════
     Profile README — priyansh-m-patel
     Search for "TODO" to find the links you still need to fill in.
     ═══════════════════════════════════════════════════════════════ -->

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:0f2027,50:203a43,100:2c5364&text=Priyansh&fontColor=ffffff&fontSize=64&fontAlignY=38&desc=RTL%20Design%20%C2%B7%20Computer%20Architecture%20%C2%B7%20VLSI&descSize=18&descAlignY=60&animation=fadeIn" alt="Priyansh — RTL Design, Computer Architecture, VLSI" />

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=3200&pause=900&color=58A6FF&center=true&vCenter=true&width=700&lines=Turning+Boolean+logic+into+working+processors;Building+out-of-order+CPUs+in+SystemVerilog;From+RTL+to+GDSII%2C+one+timing+path+at+a+time;Open+to+RTL+Design+%2F+ASIC+internships)](https://github.com/priyansh-m-patel?tab=repositories)

<br/>

![ECE](https://img.shields.io/badge/B.Tech_ECE-PDEU_Ahmedabad-0A66C2?style=for-the-badge)
![Batch](https://img.shields.io/badge/Class_of-2028-2ea043?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-VLSI_%2F_RTL-8957e5?style=for-the-badge)
![Status](https://img.shields.io/badge/Seeking-RTL_%2F_ASIC_Internships-f78166?style=for-the-badge)

[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:priyansh.patel.m@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-priyansh001-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/priyansh001/)
[![GitHub](https://img.shields.io/badge/GitHub-Projects-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/priyansh-m-patel?tab=repositories)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-2c5364?style=for-the-badge&logo=githubpages&logoColor=white)](https://priyansh-m-patel.github.io)

</div>

---

## `> whoami`

```systemverilog
module priyansh (
  input  logic coffee,
  input  logic curiosity,
  output logic working_silicon
);
  // B.Tech ECE @ PDEU, Ahmedabad · Class of 2028
  // I like understanding hardware by building it:
  // pipelines, schedulers, register files, and the timing that keeps them honest.
  assign working_silicon = coffee & curiosity;
endmodule
```

I enjoy building digital systems from the ground up: turning Boolean logic into working processors and following how hardware becomes silicon. I'm looking for **RTL Design / ASIC internships** at semiconductor product companies.

---

## 🚀 Flagship Project

<table>
<tr>
<td width="62%" valign="top">

### 🧠 Out-of-Order Execution Engine
**4-issue superscalar · RV32I · Tomasulo-based · SystemVerilog**

A from-scratch out-of-order core, verified against a C++ instruction-set simulator used as the golden reference.

- **Register renaming** with RAT + physical register file
- **Reservation stations** for dynamic scheduling
- **Reorder buffer** for in-order commit
- **CDB arbitration** across 4 issue lanes
- **Golden-model verification** against a C++ ISS

[**→ View repository**](https://github.com/priyansh-m-patel?tab=repositories) <!-- TODO: replace with the exact repo link -->

</td>
<td width="38%" valign="top">

```mermaid
flowchart TD
  A[Fetch] --> B[Decode]
  B --> C[Rename<br/>RAT / PRF]
  C --> D[Dispatch]
  D --> E[Reservation<br/>Stations]
  E --> F[Execute]
  F --> G{{CDB}}
  G --> E
  G --> H[ROB]
  H --> I[Commit]
```

</td>
</tr>
</table>

---

## 🛠️ More Projects

| Project | What it is | Tools |
|---|---|---|
| **Power-of-2 Divider** | Full **RTL → GDSII** flow: synthesis, place & route, timing signoff | Synopsys DC · IC Compiler II · PrimeTime · VCS · Verdi |
| **32-bit 5-Stage Pipelined RISC** | MIPS-like processor in Verilog: IF-ID-EX-MEM-WB pipeline, stall + NOP hazard handling, two-phase clock, behavioral memory model. Design notes in [`docs/architecture.md`](https://github.com/priyansh-m-patel?tab=repositories) <!-- TODO: link to the exact file --> | Verilog · ModelSim · GTKWave |
| **MIT 6.004 Beta Processor** | Verilog implementation of the Beta ISA, worked through as a structured architecture course | Verilog |

<!-- TODO: link each project name to its repo, e.g. **[Power-of-2 Divider](https://github.com/priyansh-m-patel/REPO)** -->

---

## 🔬 Focus Areas

- 🧠 **Digital design & computer architecture**
- ⚙️ **RTL design** in Verilog / SystemVerilog
- 🧩 **Microarchitecture**: pipelines, out-of-order execution, ALUs, control units
- 🖥️ **FPGA prototyping & verification**
- 📐 **ASIC flow**: synthesis, physical design, static timing analysis
- ⚡ **Efficient hardware for edge computing**

---

## 🧰 Toolbox

<div align="center">

**Languages & Design**

![SystemVerilog](https://img.shields.io/badge/SystemVerilog-1f6feb?style=for-the-badge)
![Verilog](https://img.shields.io/badge/Verilog-CC0000?style=for-the-badge)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![RISC-V](https://img.shields.io/badge/RISC--V-283272?style=for-the-badge&logo=riscv&logoColor=white)

**Simulation & FPGA**

![ModelSim](https://img.shields.io/badge/ModelSim-0076A8?style=for-the-badge)
![Vivado](https://img.shields.io/badge/Vivado-E01F27?style=for-the-badge)
![GTKWave](https://img.shields.io/badge/GTKWave-555555?style=for-the-badge)
![VCS](https://img.shields.io/badge/Synopsys_VCS-8957e5?style=for-the-badge)
![Verdi](https://img.shields.io/badge/Verdi-8957e5?style=for-the-badge)

**ASIC Flow**

![Design Compiler](https://img.shields.io/badge/Design_Compiler-8957e5?style=for-the-badge)
![ICC2](https://img.shields.io/badge/IC_Compiler_II-8957e5?style=for-the-badge)
![PrimeTime](https://img.shields.io/badge/PrimeTime-8957e5?style=for-the-badge)

**Environment**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)

</div>

---

## 🎯 Currently

- 🔬 Deepening **out-of-order microarchitecture** and verification against the C++ ISS
- 📐 Exploring the open-source **OpenLane** ASIC flow alongside the commercial tool flow
- 🌐 Exploring VLSI hackathons and contests (Tiny Tapeout, Hack@DAC, VLSID 2027)
- 🤝 Looking for **RTL Design / ASIC Intern** roles

---

<details>
<summary><b>📊 GitHub snapshot</b></summary>

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=priyansh-m-patel&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&count_private=true" alt="GitHub stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=priyansh-m-patel&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Top languages" />

</div>

</details>

---

## 🧭 Engineering Philosophy

> *"Hardware is where software meets physics, and timing is everything."*

---

## 📫 Let's Connect

<div align="center">

Happy to talk about CPU microarchitecture, RTL design, or internship opportunities.

[![Email](https://img.shields.io/badge/Email_me-priyansh.patel.m%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:priyansh.patel.m@gmail.com)
[![LinkedIn](https://img.shields.io/badge/Message_me_on-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/priyansh001/)

<br/>

🎓 **PDEU** · Electronics & Communication Engineering

<sub><code>// timing met. slack: positive. 🟢</code></sub>

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:2c5364,50:203a43,100:0f2027&section=footer" alt="" />
