# Copyright (c) 2026, Texas Instruments Incorporated
# SPDX-License-Identifier: BSD-3-Clause

# Certified PHY settings exported from SmartRF Studio. Each file exports one
# LRF_Config named LRF_config_<phy>; everything else is static. TX shapes are
# renamed (phyShape*) because LRF.h declares the LRF_shape* names extern.
# Configs that no driver references are dropped by the linker.

zephyr_library()

zephyr_library_sources(
  rcl_settings_ble5_1m_2m_coded_generic.c
  rcl_settings_ieee_802_15_4_generic.c
  rcl_settings_prop_250kbps_msk_fec.c
  rcl_settings_prop_2mbps_320khz_gfsk.c
  )
