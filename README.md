# Seyed Ali Abdollahian

Control and AI researcher and engineer. B.Sc. in Electrical Engineering (Control), Amirkabir University of Technology (Tehran Polytechnic), 2020–2025.

My work sits at the intersection of deep reinforcement learning, medical image analysis, time-series modeling, and embedded systems. I build models in PyTorch, test control policies in simulation and on hardware, and ship agentic developer tools.

## Selected Publications

- **A software approach for the densification of sparse OCTA volumes to achieve 3D visualization of retinal vasculature**  
  *Discover Medicine*, 3, 113 (2026) · [DOI: 10.1007/s44337-026-00676-8](https://doi.org/10.1007/s44337-026-00676-8)
- **Enhancing Autonomous Vehicle Control through Sensor Fusion, NARX-based Reinforcement Learning with Soft Actor-Critic (SAC) in CARLA Simulator**  
  *RoboCup Symposium 2024* (2025) · [DOI: 10.1007/978-3-031-85859-8_19](https://doi.org/10.1007/978-3-031-85859-8_19)
- **NARX Transformer: A Dynamic Model for Leveraging Multi-Cycle Data in Long-Term Battery State of Health Estimation**  
  *IEEE Transactions on Instrumentation and Measurement* (2024) · [DOI: 10.1109/TIM.2024.3460947](https://doi.org/10.1109/TIM.2024.3460947)

## Projects

### Research & Autonomous Systems
- [RL-SAC-CARLA](https://github.com/aliansgp/RL-SAC-CARLA): Autonomous driving in CARLA using Soft Actor-Critic (SAC) with RGB-LiDAR residual sensor fusion; extended in my B.Sc. thesis with hierarchical deep reinforcement learning.
- [NARX-Transformer-SoH](https://github.com/aliansgp/NARX-Transformer-SoH): Multi-cycle Transformer with NARX dynamics for long-term lithium-ion battery State of Health (SoH) forecasting.
- OCTA 3D Densification & Cardiac X-Ray Tracking *(research)*: Volume interpolation and registration for sparse retinal OCTA scans, plus a binarized X-ray edge-tracking pipeline for heart-wall displacement analysis.
- Aerial Robotics & Vision *(FIRA / drone stack)*: Gate detection, corner estimation, and visual tracking pipelines tested in simulation (OpenCV/Pygame) and on DJI Tello hardware. 1st Place in Air Autonomous Race (Pro) and Technical Challenge at FIRA RoboWorld Cup Germany (2023) and FIRA RoboCup Iran (2023).

### AI Agents & Developer Tooling
- [phd-admission-audit](https://github.com/aliansgp/phd-admission-audit): Open-source `SKILL.md` for coding agents that audits PhD admission and funding odds against university hard gates, pre-admission lab-peer benchmarks, and supervisor signals.
- Agentic & Quantitative Workflows *(private/local)*: Multi-agent pipelines built with LangGraph, LangChain, RAG, and MCP, alongside Python backtesting and statistical arbitrage tools.

### Embedded Systems & Hardware
- STM32 Firmware & Control: Bare-metal register drivers, FreeRTOS task scheduling ([`STM32_FreeRTOS_LED_Blink`](https://github.com/aliansgp/STM32_FreeRTOS_LED_Blink)), encoder-feedback motor control ([`STM32-Motor-with-encoder-controlling`](https://github.com/aliansgp/STM32-Motor-with-encoder-controlling)), NRF24L01 wireless links ([`STM32-NRF24l01`](https://github.com/aliansgp/STM32-NRF24l01)), and MQ-8 hydrogen sensor readouts ([`H2_detection_2x16LCD_STM32F767ZI`](https://github.com/aliansgp/H2_detection_2x16LCD_STM32F767ZI)).
- IoT Telemetry & Digital Design: Flask + SQLite sensor ingestion server for SIM800/SIM900 GPRS modules, plus VHDL arithmetic and basic computer architectures ([`VHDL_Adders`](https://github.com/aliansgp/VHDL_Adders), [`VHDL_Multipliers`](https://github.com/aliansgp/VHDL_Multipliers), [`Mano-basic-computer`](https://github.com/aliansgp/Mano-basic-computer)).

## Stack

- ML & Vision: Python, PyTorch, TensorFlow, OpenCV, YOLO, CARLA
- Agents & Backend: LangGraph, LangChain, RAG, MCP, Flask, SQLite
- Embedded & Control: C/C++, STM32 (HAL & register-level), FreeRTOS, MATLAB/Simulink, VHDL

## Contact

- Email: `aliansgp@gmail.com` · `aliabdollahian@aut.ac.ir`
