.. SPDX-License-Identifier: GPL-2.0
.. sectionauthor:: Tyler Baker <tyler.baker@oss.qualcomm.com>

Arduino VENTUNO Q
=================

The Arduino VENTUNO Q is based on the Qualcomm QCS8275 SoC, with four
Cortex-A78C and four Cortex-A55 cores, and boots from eMMC.

U-Boot runs at EL2 as BL33 after TF-A and OP-TEE. XBL loads TF-A BL2 from the
``tz`` partition and the FIP from the ``uefi`` partition. TF-A BL2 must already
be installed as described in the `TF-A Arduino VENTUNO Q documentation`_.

.. _TF-A Arduino VENTUNO Q documentation:
   https://trustedfirmware-a.readthedocs.io/en/latest/plat/qti/monza.html

Boot CPU
--------

The Cortex-A78C cores implement pointer authentication and the Cortex-A55 cores
do not. Linux brings up all eight cores when it starts on a core without
the feature or runs with ``arm64.nopauth``, so the board configuration moves
U-Boot to the first Cortex-A55 (MPIDR ``0x10000``) with
``CONFIG_BOOT0_QCOM_BOOT_CPU``.

Installation
------------

Build U-Boot with the TF-A/OP-TEE and board configuration fragments::

  $ export CROSS_COMPILE=<aarch64 toolchain prefix>
  $ make qcom_defconfig tfa-optee.config arduino-ventuno-q.config
  $ make -j8

Pass ``u-boot.bin`` to the TF-A build as ``BL33`` and build ``fip.elf`` as
described in the TF-A documentation.

Put the board in EDL mode and write ``fip.elf`` to both ``uefi`` slots with
`qdl <https://github.com/linux-msm/qdl>`_ and the board's eMMC firehose
programmer::

  $ qdl --storage emmc prog_firehose_ddr.elf \
      write uefi_a fip.elf write uefi_b fip.elf
