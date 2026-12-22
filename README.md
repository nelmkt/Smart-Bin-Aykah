# Aykah - آيكة

**The bin that runs itself.** Aykah makes its own power from the sun, always knows how full it is, and filters the air around it. Patented, award-winning, built and working.

[![Patent](https://img.shields.io/badge/Patent-SA49506833-a855e0?style=flat)](#recognition)
[![Award: UNCCD COP16](https://img.shields.io/badge/Award-UNCCD%20COP16-009EDB?style=flat)](#recognition)
[![Bronze: i3EC'26](https://img.shields.io/badge/Bronze-i3EC%E2%80%9926-cd7f32?style=flat)](#recognition)
[![Solar powered](https://img.shields.io/badge/Power-Solar-F5A623?style=flat)](#hardware)
[![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat&logo=raspberrypi&logoColor=white)](https://www.raspberrypi.com/)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0007--9887--0280-A6CE39?style=flat&logo=orcid&logoColor=white)](https://orcid.org/0009-0007-9887-0280)
[![License: CC0-1.0](https://img.shields.io/github/license/nelmkt/Smart-Bin-Aykah?style=flat)](LICENSE)

<p align="center">
  <img src="images/aykah.jpg" width="760" alt="The Aykah smart bin: a metal body with a front opening, side vents and the blue leaf logo">
</p>

## Why Aykah

Most bins can't tell anyone they're full, so they overflow, smell, or get emptied when they don't need to be. Aykah shows its level live, powers itself and keeps the air around it clean:

| | |
| --- | --- |
| **Runs on sunlight** | No wiring and no mains power, so it can stand anywhere outdoors |
| **Knows when it's full** | A sensor in the lid reads the level live and never touches the waste |
| **Talks to people** | A screen and status lights show its state to anyone who walks up |
| **Keeps the air fresh** | Built-in air filtration cuts the odours around it |
| **Affordable to build** | Low-cost, off-the-shelf parts, so it can be made in numbers |

I invented, designed and built Aykah in high school. It won the UN's **Young Researchers Award (Modern Technologies) at UNCCD COP16** when I was 16, and it's protected by **Patent No. SA49506833**.

**Interested in Aykah for your city, campus or company?** [Email me](mailto:nelly@nelmkt.com?subject=Aykah).

## How it works

```mermaid
flowchart LR
    S[Solar panel] --> P[Power supply]
    P --> R[Raspberry Pi]
    P --> F[Air filtration]
    U[Ultrasonic sensor<br>mounted in the lid] -- echo time --> R
    R -- fill level --> L[LCD interface]
    R -- status --> D[LED indicators]
```

1. **Sensing.** An ultrasonic sensor sits above the waste and sends out a pulse. The time the echo takes to come back gives the distance to the top of the waste: distance = speed of sound × echo time ÷ 2.
2. **Processing.** The Raspberry Pi reads the sensor continuously and turns that distance into a fill level for the bin: the closer the waste is to the sensor, the fuller the bin.
3. **Feedback.** The fill level and status go to the LCD for anyone using the bin, and the LEDs show the bin's state at a glance, so it's readable from a distance.
4. **Power.** A solar panel powers the electronics, so the bin doesn't need a mains connection and can be placed anywhere outdoors.
5. **Air.** An air filtration unit cleans the air around the bin to cut odours.

## Hardware

| Component | Role in the system |
| --- | --- |
| **Raspberry Pi** | The controller: reads the sensor, computes the fill level and drives the display and indicators |
| **Ultrasonic sensor** | Non-contact distance measurement from the lid down to the waste, for real-time fill monitoring |
| **LCD interface** | Shows the bin's fill status and information to the user |
| **LED status indicators** | Show the bin's state at a glance |
| **Solar panel** | Powers the system for autonomous, off-grid operation |
| **Air filtration** | Filters the air around the bin |

**Design choices**

- **Non-contact sensing.** An ultrasonic sensor never touches the waste, so it doesn't get dirty or damaged, and it works for any kind of rubbish.
- **Off-the-shelf parts.** Every component is cheap and easy to find, which keeps the bin affordable enough to deploy in numbers.
- **Off-grid by design.** Solar power means no wiring to install, so the bin can go wherever people need it.
- **Built for people, not just collectors.** The LCD and LEDs give feedback to the person throwing something away, not only to the collection team.

## From idea to working bin

1. **Concept design.** A study of how intelligent technologies could improve waste management while staying affordable and sustainable.
2. **Digital design.** The concept became a full system design bringing sensing, renewable energy and user interaction together.
3. **Structural prototype.** The first physical build validated the body of the bin before any electronics went in.
4. **Electronics integration.** The controller, sensor, display, indicators, solar panel and air filtration were added and tested in stages.
5. **Finished bin.** The final build brings the structure and the electronics together as one working system.

## Designed around real people

Alongside the build, I combined qualitative and quantitative research:

- Literature review
- Prototype development and evaluation
- User-centred design
- Community surveys and data analysis

A public survey of **222 participants** looked at how people actually dispose of waste, their environmental awareness, and whether they would accept smart waste technology. Those answers shaped the user-facing side of the design.

## Impact

Aykah was developed to show how emerging technologies can improve urban sustainability through affordable, intelligent waste management. It contributes to:

- **SDG 11:** Sustainable Cities and Communities
- **SDG 12:** Responsible Consumption and Production
- **SDG 13:** Climate Action

## Recognition

- **Young Researchers Award, Modern Technologies**, United Nations Convention to Combat Desertification (UNCCD) COP16, 2024, received at 16
- **Patent No. SA49506833**, inventor: Nelly Almaktoum
- **Bronze medal**, International Invention, Innovation & Entrepreneurship Idea Competition 2026 (i3EC’26), Malaysia, representing King Abdulaziz University
- Featured in the [Saudi Gazette](https://saudigazette.com.sa/article/664214/saudi-arabia/how-curiosity-led-a-saudi-teenager-to-develop-a-un-award-winning-smart-waste-management-solution)

## Citation

If you reference this work, please cite:

> Almaktoum, N. F. (2025). *Next-Gen Waste Management: A Novel Approach of Sustainable Cost-Effective Technological Innovations in Smart Bins.* Unpublished research project.

Citation metadata is in [`CITATION.cff`](CITATION.cff).

## Author

**Nelly F. Almaktoum**, Saudi researcher and innovator
[GitHub](https://github.com/nelmkt) | [LinkedIn](https://www.linkedin.com/in/nelmkt/) | [ORCID](https://orcid.org/0009-0007-9887-0280)

## Licence

© 2025 Nelly F. Almaktoum. All rights reserved.
