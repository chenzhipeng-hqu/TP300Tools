# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Environment and commands

This is a Python/PySide6 desktop utility. Install its pinned compatibility dependencies with:

```bash
python3 -m pip install -r requirements.txt
```

Run the application from the repository root (the entry module changes its working directory to the root):

```bash
python3 project/main.py
```

Regenerate the checked-in PySide6 UI binding after editing [project/tp300.ui](project/tp300.ui):

```bash
bash scripts/buildui.sh
# equivalent: pyside6-uic -o project/ui.py project/tp300.ui
```

The repository has a legacy `unittest` runner, but its current suite is empty and writes `UnittestTextReport.txt` to the current directory:

```bash
python3 tests/test_main.py
```

There is no configured linter, type checker, pytest suite, or executable packaging workflow. `scripts/package.bat` only creates a source distribution via `setup.py`; `scripts/freeze.*` only capture the installed environment into `requirements.txt`.

## Architecture

- [project/main.py](project/main.py) is the sole application entry point. It creates the `QApplication`, instantiates `UI_MainWindow`, discovers serial ports, and wires UI actions to command operations. `UI_MainWindow` owns the selected serial connection, `CmdCommon`, and an `EventThread`.
- [project/tp300.ui](project/tp300.ui) is the Qt Designer source; [project/ui.py](project/ui.py) is generated code. Make UI layout or text changes in the `.ui` file, then regenerate `ui.py`; do not hand-maintain the generated module.
- `EventThread` in [project/main.py](project/main.py) runs continuously. Its events perform node discovery or the firmware transfer: enter bootloader, send the file size, then send the selected firmware in 1 KiB blocks with up to three retries. It emits Qt signals for GUI-safe progress and completion updates.
- [project/cmd_common.py](project/cmd_common.py) is the command layer. It defines command IDs and board types, constructs common/bootloader payloads, discovers and assigns nodes, and delegates synchronous request/response handling to `ProtTp`. [project/cmd_power.py](project/cmd_power.py) contains power-board-specific commands; `cmd_digital_io.py` is a parallel placeholder.
- [project/prot_tp.py](project/prot_tp.py) is the transport protocol currently used by `CmdCommon`. It packages one or multiple CAN-over-serial frames, waits for flow-control/response data, and invokes command callbacks. Its device must be set through `CmdCommon.set_dev()` before sending commands.
- [project/prot_usb.py](project/prot_usb.py) opens the pyserial device used by the GUI. [project/prot_uart.py](project/prot_uart.py) is a more complete alternate UART framing implementation with a receiver thread, CAN frame reassembly, flow control, and condition-based callbacks; do not confuse it with the active `ProtTp` path.
- Firmware samples are stored in [datas/bin](datas/bin). The GUI currently builds selected paths relative to `bin/`, while startup changes the process directory to the repository root; verify path handling when changing firmware selection or launch behavior.
- [project/log.py](project/log.py) configures DEBUG logging to both the console and date-stamped files under `log/`. Modules commonly instantiate it at import time.

## Protocol references

The authoritative TP300 MCU protocol documents are maintained outside this repository. Consult them before changing frame encoding, command payloads, response parsing, node assignment, or board-specific commands:

- [CAN communication and common commands](../../mcu/gd32/codes/tp300_mcu/documentation/06.通信协议.md)
- [USB-to-CAN framing](../../mcu/gd32/codes/tp300_mcu/documentation/07.USB2CAN协议.md)
- [Power-board commands](../../mcu/gd32/codes/tp300_mcu/documentation/power/03.通信协议.md)

The common `查询板卡信息` (`cmd0=0x01`, `cmd1=0x04`) response includes the board type and one or two program-version records. Each record contains program area, software type (ARM/FPGA/V56), and a packed timestamp/hardware revision; parse these fields when displaying board versions after discovery.

## Protocol conventions

`CmdCommon` encodes the first payload byte as `(command_group << 5) | command`. The transport distinguishes single-frame payloads (up to 10 bytes) from multi-frame payloads, which require a first-frame response before consecutive frames are sent. Preserve the callback contract `callback(node, rx_buff) -> bool` when adding commands or changing protocol flow.
