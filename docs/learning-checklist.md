# Embedded Systems / VxWorks Learning Checklist

Source: embedded-systems-learning.docx. Tick items as you go.

## Week 1 - VxWorks 7 SDLC on the Pi

### Set up the VxWorks 7 SDK and boot a prebuilt image
- [ ] Install the SDK on Ubuntu (or decide to stay on Windows)
- [ ] Boot the prebuilt image under QEMU
- [ ] Boot the Pi 4 over UART serial and the network; save the boot log
- [ ] Check whether the SDK image includes container support (note result)

### Build and deploy an RTP
- [ ] Build a hello-world RTP with the SDK's command-line/CMake flow
- [ ] Load and run it on the target over the network
- [ ] Write a multi-task RTP: message queues, semaphores, periodic timer task

### Monitor and debug on target
- [ ] Inspect task states and stack usage from the VxWorks shell
- [ ] Attach a remote debugger (GDB/SDK tooling) and step through the RTP
- [ ] Break it on purpose: stack overflow and priority inversion; then fix
- [ ] Measure scheduling jitter of the periodic task

### Write the 6.9 vs 7 differences note
- [ ] Document build system, RTP vs kernel-mode, tooling and API differences
- [ ] Write the 6.9 vs 7 comparison from public Wind River docs and own experiments only

## Week 2 - Boot chain and Embedded Linux (Yocto)

### Understand the Pi 4 boot sequence
- [ ] Capture a full UART boot log
- [ ] Annotate each stage: ROM, EEPROM, firmware, U-Boot, kernel, init
- [ ] Draw the boot sequence from memory

### Build a Yocto image for the Pi 4
- [ ] Set up poky + meta-raspberrypi and start the first build early
- [ ] Boot the image on the Pi 4
- [ ] Add your own recipe/layer that installs a small app

### Take control of the bootloader
- [ ] Use the U-Boot console: printenv, setenv, bootcmd
- [ ] Write a boot script that selects the kernel and device tree
- [ ] Read and modify a device tree (.dts) node

### Network boot
- [ ] Serve the kernel and device tree over TFTP
- [ ] Mount the root filesystem over NFS
- [ ] Try Pi 4 firmware-level network boot if the EEPROM allows it
- [ ] Compare against the VxWorks boot flow from week 1

## Week 3 - OTA updates and containers

### A/B OTA update with rollback
- [ ] Create an A/B partition layout in the Yocto image
- [ ] Integrate RAUC (or SWUpdate/Mender) with the bootloader
- [ ] Build and install a signed update bundle
- [ ] Ship a deliberately bad image and confirm automatic rollback
- [ ] Serve updates from a local HTTP server and poll from the device

### Learn container fundamentals
- [ ] Run Docker on Raspberry Pi OS; inspect namespaces and cgroups
- [ ] Build a small image for arm64

### Containers on your embedded image
- [ ] Add containerd or Podman to the Yocto image
- [ ] Run the same app natively and in a container; compare
- [ ] If supported, repeat on the VxWorks SDK image

## Week 4 - Zephyr and capstone

### Zephyr basics
- [ ] Install Zephyr and west; run samples on QEMU or native_sim
- [ ] Understand Devicetree and Kconfig as used in Zephyr
- [ ] Run on real hardware (a supported MCU board)

### Port the week 1 app to Zephyr
- [ ] Port threads, message queue, semaphore and timer
- [ ] Write the VxWorks-to-Zephyr API mapping table
- [ ] Try MCUboot with a signed image update

### Capstone and write-up
- [ ] Telemetry app running on VxWorks and Zephyr
- [ ] Linux OTA + container setup from weeks 2-3 in the same repo
- [ ] Public Git repo with README and architecture diagram
- [ ] Write a short blog/notes page on RTOS vs Linux tradeoffs
- [ ] Do a mock interview: explain boot chain, OTA, and RTP model out loud

## Stretch - concepts worth adding

### Real-time fundamentals
- [ ] Measure latency with cyclictest on PREEMPT_RT Linux vs VxWorks
- [ ] Read about priority inheritance, WCET, and rate-monotonic scheduling

### Security and secure boot
- [ ] Learn the chain of trust: secure boot, signed images, key storage
- [ ] Read about TrustZone/TPM and generate an SBOM for your Yocto image

### Debugging and tracing tools
- [ ] Learn JTAG/SWD basics and use a logic analyzer on a GPIO or UART
- [ ] Try a tracing tool (LTTng or Tracealyzer) on a real-time task set

### Drivers, MMU/MPU and memory protection
- [ ] Write a simple GPIO or character driver (Linux or Zephyr)
- [ ] Read about MMU vs MPU and how RTPs get memory isolation

### CI/CD and testing for embedded
- [ ] Add CI that builds your Yocto/Zephyr app in a container
- [ ] Run automated tests on QEMU or native_sim in CI
- [ ] Read about hardware-in-the-loop testing

### Safety, certification and coding standards
- [ ] Read about MISRA C, DO-178C, IEC 61508 and ISO 26262 at overview level
- [ ] Read about VxWorks partitioning/hypervisor for mixed-criticality systems

### Device messaging and fleet telemetry
- [ ] Publish telemetry over MQTT to a local broker
- [ ] Read about DDS, TSN and PTP time sync for real-time networks
