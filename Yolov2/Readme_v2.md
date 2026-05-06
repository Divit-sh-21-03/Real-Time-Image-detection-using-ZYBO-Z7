# README.md: YOLOv2 Accelerator FPGA Pipeline

This document outlines the complete end-to-end pipeline for generating, integrating, and running a YOLOv2 accelerator on a ZYBO Z7-20 FPGA board, including custom PetaLinux environment setup and testbench simulation.

## Phase 1: Creating the YOLOv2 Accelerator IP

This section covers the process of generating the `yolov2_accelerator` IP using Vivado.

* **Create a Project**: Open Vivado and create a new project.
* **Add Sources**: Add all Verilog files located in the `01_Source` directory to the project. Then, select the **Zybo Z7-20** board and complete the project creation.
* **Verify Hierarchy**: Once the project is created, check the **Design Sources** tab to ensure that the `yolov2_accelerator` top module and its submodules are correctly loaded.
* **Package IP**: To integrate the design into an actual FPGA system, package the project as an IP by navigating to **Tools > Create and Package New IP > Package your current project**. Please remember the **IP location** path, as it will be needed in the next steps.

## Phase 2: FPGA System Integration & Block Design

In this section, you will create the HDL wrapper by integrating the accelerator IP into the full FPGA system using Vivado Block Design.

* **Create a New Project**: Launch Vivado and create a **new project** (separate from the one created in Phase 1). During the project creation wizard, do **not** add any Verilog sources or constraint files. Simply select the **ZYBO Z7-20** as the target board and complete the project creation.
* **Add IP Repository**: In the newly created project, click **Project Manager > Settings** in the Flow Navigator. Navigate to **IP > Repository**, click the **'+'** button, and select the directory containing the IP generated in Phase 1. Verify that the custom IP appears in the list, then click **Apply** and **OK**.
* **Create Block Design**: Click **IP INTEGRATOR > Create Block Design**.
* **Add Zynq PS**: Click the **'+'** button in the Diagram window to add the **ZYNQ7 Processing System** block, then click **Run Block Automation**.
* **Customize Zynq Block**: Double-click the ZYNQ7 Processing System to open the configuration window, enable **HP0** and **HP2** Slave interfaces in the PS-PL Configuration, and set **FCLK_CLK0** to **100 MHz** in the Clock Configuration. You can safely ignore Critical Warnings related to Clock Skew.
* **Connect Blocks**: Add the remaining blocks and **manually** connect the ports (DO NOT click Run Connection Automation).
* **Address Editor**: Open the **Address Editor** tab and configure the addresses manually. If they are unmapped or you cannot set them, right-click and select **Assign All**.
* **Validate Design**: Click the **Validate Design** button to ensure the design is valid, ignoring any Clock Skew Critical Warnings.
* **Create HDL Wrapper**: In the **Sources** window, right-click your block design file (`.bd`) and select **Create HDL Wrapper**, choosing "Let Vivado manage wrapper and auto-update".

## Phase 3: Synthesis, Implementation & XSA Generation

This section covers synthesizing and implementing the HDL wrapper to extract an **XSA file** containing the bitstream.

* **Generate Scripts**: Click **Generate Bitstream** under the **Program and Debug** section. If prompted that there are no implementation results, click **Yes**. When the launch runs window appears, select **Generate scripts only** and click **OK**.
* **Verify Runs**: Scripts for each block will generate in the **Out-of-Context Module Runs** tab.
* **Adjust Strategy**: Using the default strategy often results in timing violations, so you must change the synthesis/implementation strategy depending on your Vivado version (2023.2 or 2025.1).
* **Launch Runs**: Click **Generate Bitstream** again, select **Launch runs on local host**, and click **OK** to proceed with synthesis, implementation, and bitstream generation.
* **Export Hardware**: Once successful, navigate to **File > Export > Export Hardware**.
* **Include Bitstream**: Ensure you select **Include bitstream** to package the bitstream within the XSA file. Remember the export path of the XSA file, as all tasks in Vivado are now complete.

## Phase 4: PetaLinux Build Environment

Generate the OS using the XSA file exported in the previous section. Note: this requires an Ubuntu environment (128GB+).

* **Install Dependencies**: Install the specific system dependencies using `apt-get` commands appropriate for your Vivado version (e.g., Ubuntu 22.04.2 for Vivado 2023.2 or Ubuntu 22.04.5 for Vivado 2025.1).
* **Installation & Setup**: Download the matching PetaLinux installer, create a workspace (`mkdir -p ~/petalinux`), and run the installer. Reconfigure `dash` to use `bash` (select **NO** when prompted), and source the `settings.sh` script to set up the environment.
* **Create Project**: Create a new project named `yolo` using the Zynq template via `petalinux-create -t project -n yolo --template zynq`.
* **Update Device Tree**: Modify the `system-user.dtsi` file to include a reserved memory buffer block at `0x30000000` with a size of `0x10000000`.
* **Import Hardware**: Import your generated XSA file using `petalinux-config --get-hw-description <path_to_your_xsa_directory>`.
* **Rootfs Configuration**: Run `petalinux-config -c rootfs` and enable specific packages: `make`, `make-dev`, `libstdc++`, `libstdc++-dev`, `packagegroup-core-buildessential`, and `packagegroup-core-buildessential-dev`.
* **Build & Package**: Build the project using `petalinux-build`. Then, navigate to `images/linux` and run `petalinux-package --boot --fsbl ./zynq_fsbl.elf --fpga ./system.bit --u-boot` to package the boot files (`boot.scr`, `boot.bin`, `image.ub`). If `system.bit` is missing, extract it from your `.xsa` file, rename it, and retry.
* **Application Setup**: Download the YOLOv2 software files and unzip them. Note that the weights and bias are quantized to **INT16** and stored in the order: Width > Height > Input Channel > Output Channel.
* **Prepare SD Card**: Format your Micro SD card with a 500MB FAT32 partition for the boot files and a remaining EXT4 partition for the unzipped `yolov2` folder.
* **Boot Preparation**: Insert the SD card into the board and ensure the **JP5** jumper is set to **SD/QSPI** mode.

## Phase 5: Running the Accelerator Application

Follow these steps to perform inference on the board.

* **Hardware Setup**: Connect the ZYBO Z7-20 to your PC via UART and power it on.
* **Login**: Launch PuTTY with a baud rate of **115200**, wait for boot, and log in with username `petalinux` and password `root`.
* **Build Application**: Navigate to the EXT4 partition (`cd /run/media/mmcblk0p2/yolov2`) and compile the application using `make Acc_test`. You can safely ignore any warnings during the build.
* **Verify Build**: Check the file list to confirm that the `.o` files and `Acc_test` executable were created.
* **Run Inference**: Execute `sudo ./Acc_test` to verify operation.
* **Check Results**: The object detection process and results will display in the terminal, and result images (e.g., `prediction.png`) will be generated in the directory.

## Appendix: Testbench Simulation

This section provides a testbench environment to verify and simulate the `yolov2_accelerator` (Verilog implementation) using Vivado.

* **Download & Prepare**: Download the external testbench files from the provided Google Drive link, unzip them, and move the contents to the `Appendix_Testbench` directory.
* **Add Simulation Sources**: Open your original Vivado IP project, click to add simulation sources, and select all `.v` files inside the testbench folder. Verify the hierarchy.
* **Configure Parameters**: Open `yolov2_accelerator_tb.v` and modify lines 4, 5, and 6. Set `i` to the layer index, update `your_txt_path` to match your directory, and select the `sim_type` (`"real_image"` for actual pixel data or `"test"` for sequential values).
* **Run Simulation**: Click **Run Simulation** in the Flow Navigator to view the detailed waveforms and verify behavior.