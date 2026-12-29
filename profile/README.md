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
> Gluur is in development. You can [download updates](https://github.com/gluur/gluur/releases) for a NanoKVM that already runs Gluur, and a [package](https://github.com/gluur/server/releases) for the Raspberry Pi and PiKVM. For a first installation on a NanoKVM, [build the SD card image](https://github.com/gluur/gluur/blob/main/BUILDING.md) yourself for now. [What works today](https://gluur.github.io/docs/project/status/) has the details.

## Devices

| Supported | In development |
|---|---|
| [NanoKVM Cube](https://gluur.github.io/docs/hardware/nanokvm-cube/), [Lite](https://gluur.github.io/docs/hardware/nanokvm-lite/), and [PCIe](https://gluur.github.io/docs/hardware/nanokvm-pcie/) | [Raspberry Pi 4](https://gluur.github.io/docs/hardware/raspberry-pi-4/), PiKVM [V3](https://gluur.github.io/docs/hardware/pikvm-v3/), [V4 Mini](https://gluur.github.io/docs/hardware/pikvm-v4-mini/), and [V4 Plus](https://gluur.github.io/docs/hardware/pikvm-v4-plus/), [JetKVM](https://gluur.github.io/docs/hardware/jetkvm/), Luckfox PicoKVM |

## Repositories

| Repository | Contents | Public |
|---|---|---|
| [`gluur/gluur`](https://github.com/gluur/gluur) | **Start here.** Images for the devices, the program that builds them, the firmware files, and the [kernels and boot loaders](https://github.com/gluur/gluur/tree/main/soc) for each chip | Yes |
| [`gluur/server`](https://github.com/gluur/server) | Server and page in the browser, for all devices | Yes |
| [`gluur/alpine`](https://github.com/gluur/alpine) | System for the NanoKVM, based on Alpine Linux | Yes |
| [`gluur/linux-sg200x`](https://github.com/gluur/linux-sg200x) | Linux 5.10 for the NanoKVM, for versions up to 0.1.0-rc.3. Newer kernels are in `gluur/gluur` | Yes, archived |
| [`gluur/gluur.github.io`](https://github.com/gluur/gluur.github.io) | Documentation | Yes |
