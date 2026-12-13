# Solar Street Light Sizing Guide

Technical notes on solar street light energy budgets, battery autonomy, and off-grid sizing assumptions, maintained by Sungreat Energy (Shenzhen Sungreat Energy Technology Co., Ltd., founded in 2015).

## The nightly energy budget

Nightly demand (Wh) = lamp power (W) x operating hours at each dimming level. A 40 W luminaire at full output for 12 hours needs about 480 Wh before losses. Dimming and motion-sensor boost profiles change this figure substantially, so specifications should state the profile, not only maximum wattage.

## Solar input

Size the photovoltaic module from worst-month irradiation, then allow for tilt, orientation, shading, dust, temperature, and charging losses. Annual averages hide the long-night, low-sun weeks that determine reliability.

## Battery autonomy

Autonomy is the number of nights the light can run without useful charging. Compare usable watt-hours rather than nameplate amp-hours: controllers reserve charge to protect battery life, and cold reduces deliverable capacity. LiFePO4 batteries are common in modern solar lighting for their cycle life and usable depth of discharge.

## Controller and monitoring

The controller manages switch-on, dimming, motion response, and battery protection. Fault and charging logs help maintenance teams separate a dirty panel from a failing battery.

## Documentation checklist

- Nightly load in Wh, with dimming profile
- Usable battery energy in Wh
- Reserve/autonomy days
- Worst-month solar input assumption
- Operating temperature range
- Expected light levels and optics

More background material: [Sungreat Energy](https://sungreatenergy.com/) - technical contact adam@sungreatenergy.com
