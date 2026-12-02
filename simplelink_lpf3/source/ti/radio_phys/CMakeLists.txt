# Copyright (c) 2026, Texas Instruments Incorporated
# SPDX-License-Identifier: BSD-3-Clause

if(CONFIG_SIMPLELINK_F3_RADIO_PHYS)
  add_subdirectory_ifdef(CONFIG_HAS_CC23X0_SDK cc23x0r5)
endif()
