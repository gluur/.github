<p align="center"><a href="https://gluur.github.io"><img src="https://gluur.github.io/img/hero.svg" alt="Gluur: a yellow face peeks over a wall" width="100%"></a></p>

<h3 align="center">Your computer, from any browser</h3>

<p align="center">
  <a href="https://gluur.github.io">Documentation</a> ·
  <a href="https://gluur.github.io/docs/hardware/">Supported hardware</a> ·
  <a href="https://github.com/gluur/gluur">Start page of the project</a>
</p>

Gluur is open source software for a KVM over IP: a small device that you connect to a computer. You see its screen and use its keyboard, mouse, and power button from a browser, even in the BIOS or after a crash. Nothing is installed on the computer, and no cloud service is needed.

The video stack is open too, wherever that is possible. For the NanoKVM, we wrote the firmware of the H.264 encoder ourselves.

> [!NOTE]
> Gluur is in development, and there is no image to download yet. [What works today](https://gluur.github.io/docs/project/status/) has the details.

## Devices

| Supported | In development |
|---|---|
| [NanoKVM Cube](https://gluur.github.io/docs/hardware/nanokvm-cube/), [Lite](https://gluur.github.io/docs/hardware/nanokvm-lite/), and [PCIe](https://gluur.github.io/docs/hardware/nanokvm-pcie/) | [Raspberry Pi 4](https://gluur.github.io/docs/hardware/raspberry-pi-4/), PiKVM [V3](https://gluur.github.io/docs/hardware/pikvm-v3/), [V4 Mini](https://gluur.github.io/docs/hardware/pikvm-v4-mini/), and [V4 Plus](https://gluur.github.io/docs/hardware/pikvm-v4-plus/), [JetKVM](https://gluur.github.io/docs/hardware/jetkvm/), Luckfox PicoKVM |

## Repositories

| Repository | Contents | Public |
|---|---|---|
| [`gluur/gluur`](https://github.com/gluur/gluur) | **Start here.** Images for the devices, the program that builds them, and the firmware files | Yes |
| [`gluur/server`](https://github.com/gluur/server) | Server and page in the browser, for all devices | Yes |
| [`gluur/alpine`](https://github.com/gluur/alpine) | System for the NanoKVM, based on Alpine Linux | Yes |
| [`gluur/linux-sg2002`](https://github.com/gluur/linux-sg2002) | Kernel, drivers, and encoder firmware for the NanoKVM | Yes |
| [`gluur/boot-sg2002`](https://github.com/gluur/boot-sg2002) | Boot loader for the NanoKVM | Yes |
| [`gluur/linux-rv1106`](https://github.com/gluur/linux-rv1106) | Kernel and device trees for the JetKVM and PicoKVM | Yes |
| [`gluur/boot-rv1106`](https://github.com/gluur/boot-rv1106) | Boot loader for the JetKVM and PicoKVM | Yes |
| [`gluur/linux-rv1126`](https://github.com/gluur/linux-rv1126) | Kernel and device tree for the GL.iNet Comet PoE, in development | Yes |
| [`gluur/gluur.github.io`](https://github.com/gluur/gluur.github.io) | Documentation | Yes |
