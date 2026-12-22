# Aykah - آيكة

**The bin that shows you how.** I asked 222 people what was wrong with waste in Jeddah, then invented a bin around their answers.

[![Patent](https://img.shields.io/badge/Patent-SA49506833-a855e0?style=flat)](#where-its-been)
[![Award: UNCCD COP16](https://img.shields.io/badge/Award-UNCCD%20COP16-009EDB?style=flat)](#where-its-been)
[![Bronze: i3EC'26](https://img.shields.io/badge/Bronze-i3EC%E2%80%9926-cd7f32?style=flat)](#where-its-been)
[![Solar powered](https://img.shields.io/badge/Power-Solar-F5A623?style=flat)](#how-it-works)
[![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat&logo=raspberrypi&logoColor=white)](https://www.raspberrypi.com/)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0007--9887--0280-A6CE39?style=flat&logo=orcid&logoColor=white)](https://orcid.org/0009-0007-9887-0280)
[![License: CC0-1.0](https://img.shields.io/github/license/nelmkt/Smart-Bin-Aykah?style=flat)](LICENSE)

<p align="center">
  <img src="images/aykah.jpg" width="760" alt="The Aykah smart bin: a metal body with a front opening for the screen, side lights and the blue leaf logo">
</p>

## The short version

Most smart bins are built for the truck that empties them. Aykah starts with the person standing in front of it. A screen shows people what to do and lights guide them, and the same body is designed to carry its own solar power, sense how full it is and filter odours.

I designed it and built the first unit in high school, with about **504 SAR** of electronics. It's protected by **Patent No. SA49506833**, and it won me the UN's **Young Researchers Award (Modern Technologies)** at UNCCD COP16 when I was 16.

## How this started

When I looked at the smart bins already out there, most were made for sorting recycling. Each one handled a single type of waste, and that made them expensive. I wanted one bin for everyday waste, built from parts anyone can buy, that people would actually want to use.

So before designing anything in detail, I asked them.

## What 222 people told me

| What they said | Share | What it became in Aykah |
| --- | :---: | --- |
| A lack of public awareness stands in the way of good waste habits | **72.1%** | A screen that shows people what to do, right where they do it |
| Bins need clearer labelling | **51.4%** | Instructions in pictures and video, plus guide lights |
| Waste should be collected more often | **60.8%** | A sensor design that reports when the bin is actually full |
| They support new waste technology | **81.5%** | A reason to build it |

One finding stuck with me. 95% said waste management matters for health, but what people did didn't always match. Knowing isn't the problem on its own, so the bin has to help at the moment it counts.

## How it works

<p align="center">
  <img src="images/2-design.jpg" width="620" alt="Aykah design drawing: solar panel and ultrasonic sensor on the lid, screen on the front, filtration on the side, LED indicators and logo">
</p>

1. **Guide.** A 10.1-inch screen, driven by a Raspberry Pi, shows pictures and video on how to use the bin. Lights on the side give the signal at a glance.
2. **Sense.** An ultrasonic sensor in the lid measures the distance to the waste without touching it: distance = speed of sound × echo time ÷ 2. The shorter the distance, the fuller the bin.
3. **Power.** A detachable solar panel sits on the lid, so the bin can stand where there's no socket.
4. **Filter.** A carbon filter in the side takes care of odours.

## Building it

| The sketch | The shell | Solar panel |
| :---: | :---: | :---: |
| <img src="images/1-sketch.jpg" width="250" alt="First pencil sketches of Aykah"> | <img src="images/3-shell.jpg" width="250" alt="The aluminium shell before painting"> | <img src="images/4-solar.jpg" width="250" alt="The solar panel charging in the sun"> |
| **Electronics** | **The screen** | **The finished unit** |
| <img src="images/5-electronics.jpg" width="250" alt="Ultrasonic sensor and LEDs wired on a breadboard"> | <img src="images/6-screen.jpg" width="250" alt="Front of Aykah with the screen on and the solar panel on the lid"> | <img src="images/7-finished.jpg" width="250" alt="The finished unit with its screen on, a green side light and the solar panel on the lid"> |

## What's built and what's next

| Part | First unit (2025) | Next version |
| --- | --- | --- |
| Aluminium body | Built and finished | Steel, for a longer life outdoors |
| Screen | Installed and running | Test it with more users |
| Lights | Installed and lit | Link them to the fill level |
| Solar panel | Charged, tested and mounted on the lid | Power the screen and Raspberry Pi from it |
| Fill sensor | Designed and tried on the bench, not switched on in the bin | Install it and send live alerts |
| Odour filter | A stand-in that shows where it goes | A real carbon filter |

The first unit was made for an indoor exhibition, so the screen ran on wall power and the lights on a power bank. I haven't measured its effect on overflow, odour or collection costs yet. A monitored pilot is how I'd find out.

## What it costs

| Part | Cost |
| --- | ---: |
| Raspberry Pi | 200 SAR |
| 10.1-inch screen | 165 SAR |
| Solar panel, 5 V | 115 SAR |
| Ultrasonic sensor, HC-SR04 | 14 SAR |
| LED strip | 10 SAR |
| **Electronics in total** | **504 SAR** |

The aluminium body and the final carbon filter aren't included.

## Where it could go

- **Campuses and schools**, where a screen can teach good habits every day
- **Parks, waterfronts and events**, where there's no socket nearby
- **Cities**, where knowing which bins are full could save wasted trips

It supports the UN goals for sustainable cities (SDG 11), responsible consumption (SDG 12) and climate action (SDG 13), and Saudi Vision 2030.

**Want to pilot Aykah on your campus or in your city?** Write to me at **nelly@nelmkt.com**.

## Where it's been

- **2024:** Young Researchers Award, Modern Technologies, at the United Nations Convention to Combat Desertification (UNCCD) COP16. I was 16, the youngest of 209 researchers and professors from 36 countries
- **2024:** national recognition from the National Center for Meteorology and the Ministry of Environment, Water and Agriculture
- **2026:** bronze medal at the International Invention, Innovation & Entrepreneurship Idea Competition (i3EC’26) in Malaysia, representing King Abdulaziz University
- **Patent No. SA49506833**, inventor: Nelly Almaktoum
- **In the news:** [Saudi Gazette](https://saudigazette.com.sa/article/664214/saudi-arabia/how-curiosity-led-a-saudi-teenager-to-develop-a-un-award-winning-smart-waste-management-solution)

## Citation

If you reference this work, please cite:

> Almaktoum, N. F. (2025). *Next-Gen Waste Management: A Novel Approach of Sustainable Cost-Effective Technological Innovations in Smart Bins.* Unpublished research project.

Citation metadata is in [`CITATION.cff`](CITATION.cff).

## Author

**Nelly F. Almaktoum**, Saudi researcher and innovator
[GitHub](https://github.com/nelmkt) | [LinkedIn](https://www.linkedin.com/in/nelmkt/) | [ORCID](https://orcid.org/0009-0007-9887-0280)

## Licence

© 2025 Nelly F. Almaktoum. All rights reserved.
