<div align="center">

# Seyed Ali Abdollahian

**Control & AI Researcher · B.Sc. Electrical Engineering (Control), Tehran Polytechnic (AUT)**

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1000&color=38BDF8&center=true&vCenter=true&width=620&lines=Deep+Reinforcement+Learning+%26+Sensor+Fusion;Medical+Image+Analysis+(OCTA+%26+Cardiac+X-Ray);Time-Series+Transformers+%26+Agentic+AI;STM32+Embedded+Control+%26+Aerial+Robotics)](https://github.com/aliansgp)

[![Email](https://img.shields.io/badge/Email-aliansgp%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:aliansgp@gmail.com)
[![Academic Email](https://img.shields.io/badge/AUT-aliabdollahian%40aut.ac.ir-0F766E?style=for-the-badge&logo=academia&logoColor=white)](mailto:aliabdollahian@aut.ac.ir)
[![Profile Views](https://komarev.com/ghpvc/?username=aliansgp&style=for-the-badge&color=0e75b6)](https://github.com/aliansgp)

</div>

---

I build and test models in **PyTorch**, run control policies in **CARLA** and on **STM32 / drone hardware**, and ship **agentic developer tools**. My work spans deep reinforcement learning, medical image analysis, time-series modeling, and embedded control.

---

### Selected Publications

| Year | Venue | Title | Link |
| :--- | :--- | :--- | :--- |
| **2026** | *Discover Medicine* (3, 113) | A software approach for the densification of sparse OCTA volumes to achieve 3D visualization of retinal vasculature | [![DOI](https://img.shields.io/badge/DOI-10.1007%2Fs44337--026--00676--8-2563EB?style=flat-square)](https://doi.org/10.1007/s44337-026-00676-8) |
| **2025** | *RoboCup Symposium 2024* | Enhancing Autonomous Vehicle Control through Sensor Fusion, NARX-based Reinforcement Learning with Soft Actor-Critic (SAC) in CARLA Simulator | [![DOI](https://img.shields.io/badge/DOI-10.1007%2F978--3--031--85859--8__19-2563EB?style=flat-square)](https://doi.org/10.1007/978-3-031-85859-8_19) |
| **2024** | *IEEE Trans. Instrum. Meas.* | NARX Transformer: A Dynamic Model for Leveraging Multi-Cycle Data in Long-Term Battery State of Health Estimation | [![DOI](https://img.shields.io/badge/DOI-10.1109%2FTIM.2024.3460947-2563EB?style=flat-square)](https://doi.org/10.1109/TIM.2024.3460947) |

---

### Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/aliansgp/OCTA-3D-Densification">OCTA-3D-Densification</a></h4>
      3D retinal vasculature reconstruction from sparse OCTA B-scans using HSV layer/vessel segmentation, 5th-order spline interpolation, and ECC affine registration (<i>Discover Medicine</i> 2026; Ethics <code>IR.TUMS.FARABIH.REC.1403.024</code>).
      <br/><br/>
      <img src="https://img.shields.io/badge/Discover%20Medicine-2026-2563EB?style=flat-square" alt="Discover Medicine 2026" />
      <img src="https://img.shields.io/badge/OpenCV-SciPy-6366F1?style=flat-square" alt="OpenCV SciPy" />
      <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT" />
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/aliansgp/SAC-NARX-Fusion-CARLA">SAC-NARX-Fusion-CARLA</a></h4>
      Autonomous driving in CARLA using Soft Actor-Critic (SAC) with RGB-tracking residual sensor fusion and NARX exogenous inputs (<i>RoboCup Symposium 2024</i>, Springer LNCS).
      <br/><br/>
      <img src="https://img.shields.io/badge/RoboCup%202024-Springer%20LNCS-00629B?style=flat-square" alt="RoboCup 2024" />
      <img src="https://img.shields.io/badge/PyTorch-CARLA-EE4C2C?style=flat-square" alt="PyTorch CARLA" />
      <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/aliansgp/NARX-Transformer-SoH">NARX-Transformer-SoH</a></h4>
      Multi-cycle Transformer encoder-decoder with NARX dynamics for long-term lithium-ion battery State of Health (SoH) forecasting (<i>IEEE TIM</i> 2024, 1.4% MAPE).
      <br/><br/>
      <img src="https://img.shields.io/badge/IEEE%20TIM-2024-00629B?style=flat-square" alt="IEEE TIM 2024" />
      <img src="https://img.shields.io/badge/Time%20Series-Transformer-0EA5E9?style=flat-square" alt="Transformer" />
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/aliansgp/phd-admission-audit">phd-admission-audit</a></h4>
      Open-source <code>SKILL.md</code> for coding agents that audits PhD admission and funding odds against university hard gates, pre-admission lab-peer benchmarks, and supervisor signals.
      <br/><br/>
      <img src="https://img.shields.io/badge/Agent%20Skill-SKILL.md-10B981?style=flat-square" alt="Agent Skill" />
      <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT" />
    </td>
  </tr>
</table>

<details>
<summary><b>More Engineering Work (STM32 Control, Digital Design, Aerial Robotics)</b></summary>
<br/>

- **STM32 Firmware &amp; Real-Time Control**: Encoder motor control ([`STM32-Motor-with-encoder-controlling`](https://github.com/aliansgp/STM32-Motor-with-encoder-controlling)), FreeRTOS task scheduling ([`STM32_FreeRTOS_LED_Blink`](https://github.com/aliansgp/STM32_FreeRTOS_LED_Blink)), NRF24L01 wireless telemetry ([`STM32-NRF24l01`](https://github.com/aliansgp/STM32-NRF24l01)), MQ-8 H2 gas detection ([`H2_detection_2x16LCD_STM32F767ZI`](https://github.com/aliansgp/H2_detection_2x16LCD_STM32F767ZI)), bare-metal GPIO registers ([`STM32_GPIO_Register_Configuration`](https://github.com/aliansgp/STM32_GPIO_Register_Configuration)), microsecond timer delay ([`STM32_Micro_Second_Delay`](https://github.com/aliansgp/STM32_Micro_Second_Delay)), and LCD drivers ([`STM32_Nokia_5110_LCD`](https://github.com/aliansgp/STM32_Nokia_5110_LCD), [`STM32_LCD16x2`](https://github.com/aliansgp/STM32_LCD16x2)).
- **Digital Design (VHDL)**: Comparative RTL implementations and testbenches ([`VHDL_Adders`](https://github.com/aliansgp/VHDL_Adders), [`VHDL_Multipliers`](https://github.com/aliansgp/VHDL_Multipliers)).
- **Aerial Robotics &amp; Clinical CV**: 1st Place Air Autonomous Race Pro (FIRA Germany &amp; Iran 2023) and cardiac X-ray edge-tracking for pericardial rupture detection.

</details>

---

### Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)

</div>

---

### GitHub Stats

<div align="center">

<img height="175" src="https://github-readme-stats.vercel.app/api?username=aliansgp&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true" alt="GitHub Stats" />
<img height="175" src="https://github-readme-stats.vercel.app/api/top-langs/?username=aliansgp&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Top Languages" />

</div>
