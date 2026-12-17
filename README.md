# VeSPA

VeSPA is an academic FPGA processor project containing a pipelined CPU, a system-on-chip design, and a separate VGA project. The companion [VeSPA-Compiler](../VeSPA-Compiler) repository contains the compiler, assembler and simulator used to prepare software for the processor. This repository is an early-development snapshot; the checked-in projects and generated files reflect their original Vivado environment.

## Repository layout

- `Vivado/VeSPA_Pipeline.xpr` — main CPU and system project. Its `VeSPA_Pipeline.srcs/` directory contains Verilog sources, the block design, memory initialization files, constraints and simulation sources.
- `VeSPA_Peripherals/` — packaged custom IP, including the CPU, data memory, interconnect, interrupt controller, GPIO, UART, timer and PS/2 interfaces.
- `VGA/VGA.xpr` — separate VGA project, with its own sources, testbenches and image initialization data.
- Project `.runs`, `.sim`, `.gen` and `.ip_user_files` directories contain Vivado-generated or exported material. Some generated files and memory images are checked in; do not assume they are all disposable without checking project references.

## Requirements

- AMD/Xilinx Vivado 2023.1 for the main project; the VGA project identifies itself as 2023.1.1.
- The Zybo Z7-10 board definition and support for the `xc7z010clg400-1` device. Both projects record this board and part.
- The custom IP in `VeSPA_Peripherals/`. Vivado may require its IP repository path to be updated for your checkout.

## Open and run the main project

1. Open `Vivado/VeSPA_Pipeline.xpr` in Vivado. If prompted, review missing paths or IP upgrades before accepting changes.
2. In **Settings → IP → Repository**, check that the local `VeSPA_Peripherals` directory is available, then refresh the IP catalog if custom IP is missing. Paths saved by the original authors may need to be repaired.
3. Generate missing block-design output products if requested. Review `Vivado/VeSPA_Pipeline.srcs/constrs_1/new/Constraints.xdc` and the selected board before implementation.
4. Use **Run Simulation → Run Behavioral Simulation** to run the configured `SoC_tb` testbench. Other testbench sources are under `VeSPA_Pipeline.srcs/sim_1/` and `sources_1/imports/`.
5. For hardware, run synthesis and implementation, inspect timing and design-rule reports, generate a bitstream, and program the target using Vivado Hardware Manager.

The configured design top is `design_1_wrapper`. The CPU implementation includes fetch, decode, execute, memory and write-back logic, pipeline registers, forwarding and hazard-control modules. The block design connects the CPU to the packaged peripherals.

## Program and memory images

The main project contains `.coe` files under `Vivado/VeSPA_Pipeline.srcs/sources_1/` and generated memory copies elsewhere. Inspect the instruction-memory IP configuration to find the image actually selected by your project before replacing it, then regenerate the relevant IP output products. The companion assembler emits hexadecimal data and includes a hex-to-COE conversion utility; check the memory width and layout before using its output. Do not assume changing a generated copy updates the source used by Vivado.

## VGA project

Open `VGA/VGA.xpr` in Vivado. Its configured top is `VgaTopLevel`, and its default behavioral simulation top is `VgaTopLevel_tb`. Image `.coe` files and `ImageBufferScriptTest.py` are in `VGA/`. As with the main project, verify IP and initialization-file paths and regenerate output products if necessary.

## Notes

The projects include machine-specific paths and generated Vivado state, so a fresh checkout may need path repairs or IP regeneration. Hardware synthesis, simulation and board operation have not been verified by this documentation update. No license file is present in this checkout; check with the authors before reuse.
