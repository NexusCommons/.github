<p><a href="https://raw.githubusercontent.com/NexusCommons/.github/afbee875a2316f5a5e04f1eac4d780aa15248612/profile/assets/sequence.svg?replay=once2" title="Replay the animation"><picture>
<source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/NexusCommons/.github/afbee875a2316f5a5e04f1eac4d780aa15248612/profile/assets/assembled.svg">
<img src="https://raw.githubusercontent.com/NexusCommons/.github/afbee875a2316f5a5e04f1eac4d780aa15248612/profile/assets/sequence.svg" alt="Nexus Commons, supported by FortneyMFG">
</picture></a></p>

**Adding hardware shouldn't mean adding another app.**

Nexus Commons brings farmers, sim racers, hardware builders and developers together to build two open-source apps. Our goal is to let you add support for your hardware with a plugin and share it without maintaining a fork of the app.

<table>
<tr>
<td width="50%" valign="top">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NexusCommons/.github/afbee875a2316f5a5e04f1eac4d780aa15248612/profile/assets/AgOpenNexus-Dark-bg.svg">
<img src="https://raw.githubusercontent.com/NexusCommons/.github/afbee875a2316f5a5e04f1eac4d780aa15248612/profile/assets/AgOpenNexus-Light-bg.svg" width="226" alt="AgOpenNexus">
</picture>
<p>Guidance, autosteer, section control and rate control in one cab display. A boundary you map once should work for both planting and spraying.</p>
</td>
<td width="50%" valign="top">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NexusCommons/.github/afbee875a2316f5a5e04f1eac4d780aa15248612/profile/assets/OpenRigNexus-Dark-bg.svg">
<img src="https://raw.githubusercontent.com/NexusCommons/.github/afbee875a2316f5a5e04f1eac4d780aa15248612/profile/assets/OpenRigNexus-Light-bg.svg" width="235" alt="OpenRigNexus">
</picture>
<p>Rig controls, audio and tactile feedback in one Windows app. Switching cars should load your wheel settings and seat effects together.</p>
</td>
</tr>
<tr>
<td><b>AgOpenNexus</b><br>Private · Pre-alpha</td>
<td><b>OpenRigNexus</b><br>Private · Experimental</td>
</tr>
</table>

## How the pieces fit

A plugin should only have to solve one problem. A seat shaker needs to know when a tire slips. It shouldn't need its own connection to every racing sim. Likewise, a planter controller should be able to use the position and coverage map the guidance app already has.

We're designing a shared plugin system so each app can pass that information to plugins and give their controls a home alongside the rest of your setup.

## What would you plug in?

Start with the part of your setup that makes you open another app, enter the same settings twice or keep an old laptop around.

- [Show us your setup](https://github.com/NexusCommons/.github/issues/new?title=%5BBuild%5D+&body=%23%23%23+What+are+you+running%3F%0A%0A%0A%23%23%23+How+did+you+connect+it%3F%0A%0A%0A%23%23%23+What+still+takes+extra+work%3F%0A%0A%0A%3C%21--+This+issue+is+public.+Remove+private+coordinates%2C+credentials+and+serial+numbers.+--%3E) and tell us what works, what you've wired together and where you still get stuck.
- [Propose a plugin](https://github.com/NexusCommons/.github/issues/new?title=%5BPlugin%5D+&body=%23%23%23+Which+app+and+hardware%3F%0A%0A%0A%23%23%23+What+do+you+do+today%3F%0A%0A%0A%23%23%23+What+should+the+plugin+handle%3F%0A%0A%0A%3C%21--+This+issue+is+public.+Remove+private+coordinates%2C+credentials+and+serial+numbers.+--%3E) by describing one job it should do and what it needs from the rest of the system.

These posts are public. Please leave out field coordinates, serial numbers and access keys.

## Open hardware references

Compare [what the equipment needs](https://github.com/NexusCommons/Equipment-Interface-Index) with [what a board provides](https://github.com/NexusCommons/Board-Capability-Index). [Capability Contracts](https://github.com/NexusCommons/Capability-Contracts) defines the common format for both.

- [UM982 evaluation board](https://github.com/NexusCommons/UM982-Evaluation-Board)
- [CM4 / CM5 universal carrier](https://github.com/NexusCommons/CM4-CM5-Universal-Carrier)
- [CRSF / ELRS receiver bay](https://github.com/NexusCommons/CRSF-ELRS-Receiver-Bay)

---

<sub>[What NEXUS stands for](https://github.com/NexusCommons/.github/blob/main/profile/WORDMARK.md)</sub>

<p><sub>Supported by</sub> &nbsp;<a href="https://github.com/FortneyManufacturingLLC"><picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NexusCommons/.github/afbee875a2316f5a5e04f1eac4d780aa15248612/profile/assets/fortney-dark.svg">
<img src="https://raw.githubusercontent.com/NexusCommons/.github/afbee875a2316f5a5e04f1eac4d780aa15248612/profile/assets/fortney-light.svg" alt="FortneyMFG" width="120" align="middle">
</picture></a></p>
