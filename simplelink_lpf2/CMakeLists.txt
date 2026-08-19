if(CONFIG_HAS_CC13X2X7_CC26X2X7_SDK)
  if(CONFIG_SOC_CC1352R7 OR CONFIG_SOC_CC1352P7)
    zephyr_compile_definitions(DeviceFamily_CC13X2X7 ${COMPILER})
  elseif(CONFIG_SOC_CC2652R7 OR CONFIG_SOC_CC2652P7)
    zephyr_compile_definitions(DeviceFamily_CC26X2X7 ${COMPILER})
  endif()

  zephyr_include_directories(
	  . 
	  source 
	  source/ti/devices/cc13x2x7_cc26x2x7
  )

  zephyr_library()
  zephyr_library_sources(
	# device driverlib files
	source/ti/devices/cc13x2x7_cc26x2x7/driverlib/setup.c
	source/ti/devices/cc13x2x7_cc26x2x7/driverlib/chipinfo.c
	source/ti/devices/cc13x2x7_cc26x2x7/driverlib/aux_sysif.c
	source/ti/devices/cc13x2x7_cc26x2x7/driverlib/prcm.c
	source/ti/devices/cc13x2x7_cc26x2x7/driverlib/osc.c
	source/ti/devices/cc13x2x7_cc26x2x7/driverlib/cpu.c
	source/ti/devices/cc13x2x7_cc26x2x7/driverlib/sys_ctrl.c

	# PM
	source/ti/drivers/power/PowerCC26X2.c
	source/ti/drivers/power/PowerCC26X2_helpers.c
	source/ti/drivers/power/PowerCC26X2_calibrateRCOSC.c
	source/ti/drivers/power/PowerCC26X2_calibrateRCOSC_helpers.c
	source/ti/drivers/utils/List.c
	source/ti/drivers/rf/RFCC26X2_multiMode.c

	# DPL
	kernel/zephyr/dpl/ClockP_zephyr.c
	kernel/zephyr/dpl/HwiP_zephyr.c
	kernel/zephyr/dpl/SemaphoreP_zephyr.c
	kernel/zephyr/dpl/SwiP_zephyr.c
	kernel/zephyr/dpl/QueueP_zephyr.c
  )

  # Required for on-chip flash support
  zephyr_library_sources_ifdef(CONFIG_SOC_FLASH_CC13XX_CC26XX source/ti/devices/cc13x2x7_cc26x2x7/driverlib/flash.c)

  # Required for IEEE 802.15.4 support
  zephyr_library_sources_ifdef(CONFIG_IEEE802154_CC13XX_CC26XX 
	  source/ti/devices/cc13x2x7_cc26x2x7/rf_patches/rf_patch_cpe_multi_protocol.c
	  source/ti/devices/cc13x2x7_cc26x2x7/rf_patches/rf_patch_cpe_ieee_802_15_4.c
	  source/ti/devices/cc13x2x7_cc26x2x7/driverlib/rfc.c
  )

  # Required for IEEE 802.15.4g support
  zephyr_library_sources_ifdef(CONFIG_IEEE802154_CC13XX_CC26XX_SUB_GHZ 
	  source/ti/devices/cc13x2x7_cc26x2x7/rf_patches/rf_patch_cpe_multi_protocol.c
	  source/ti/devices/cc13x2x7_cc26x2x7/driverlib/rfc.c
  )

  # Required for BLE support
  zephyr_library_sources_ifdef(CONFIG_BLE_CC13XX_CC26XX
          source/ti/devices/cc13x2x7_cc26x2x7/rf_patches/rf_patch_cpe_bt5.c
          source/ti/devices/cc13x2x7_cc26x2x7/rf_patches/rf_patch_cpe_multi_protocol.c
          source/ti/devices/cc13x2x7_cc26x2x7/rf_patches/rf_patch_cpe_multi_bt5_coex.c
          source/ti/devices/cc13x2x7_cc26x2x7/driverlib/rfc.c
  )

  zephyr_library_sources_ifdef(CONFIG_ADC_CC13XX_CC26XX source/ti/devices/cc13x2x7_cc26x2x7/driverlib/aux_adc.c)
endif()

if(CONFIG_HAS_CC13X4_CC26X4_SDK)
  zephyr_include_directories(
	  . 
	  source 
	  source/ti/devices/cc13x4_cc26x4
  )

  zephyr_library()

  if(CONFIG_SOC_CC1354P10)
    zephyr_compile_definitions(DeviceFamily_CC13X4)
  endif()

  zephyr_library_sources(
	# device driverlib files
	source/ti/devices/cc13x4_cc26x4/driverlib/setup.c
	source/ti/devices/cc13x2x7_cc26x2x7/driverlib/setup_rom.c
	source/ti/devices/cc13x4_cc26x4/driverlib/chipinfo.c
	source/ti/devices/cc13x4_cc26x4/driverlib/aux_sysif.c
	source/ti/devices/cc13x4_cc26x4/driverlib/prcm.c
	source/ti/devices/cc13x4_cc26x4/driverlib/osc.c
	source/ti/devices/cc13x4_cc26x4/driverlib/cpu.c
	source/ti/devices/cc13x4_cc26x4/driverlib/sys_ctrl.c
	source/ti/devices/cc13x4_cc26x4/driverlib/aon_rtc.c
	source/ti/devices/cc13x4_cc26x4/driverlib/aon_event.c
	source/ti/devices/cc13x4_cc26x4/driverlib/interrupt.c
	source/ti/devices/cc13x4_cc26x4/driverlib/vims.c
	source/ti/devices/cc13x2x7_cc26x2x7/driverlib/ddi.c
	source/ti/devices/cc13x4_cc26x4/driverlib/aon_batmon.c

	# PM
	source/ti/drivers/power/PowerCC26X2.c
	source/ti/drivers/power/PowerCC26X2_helpers.c
	source/ti/drivers/power/PowerCC26X2_calibrateRCOSC.c
	source/ti/drivers/power/PowerCC26X2_calibrateRCOSC_helpers.c
	source/ti/drivers/utils/List.c
	source/ti/drivers/rf/RFCC26X2_multiMode.c

	# DPL
	kernel/zephyr/dpl/ClockP_zephyr.c
	kernel/zephyr/dpl/HwiP_zephyr.c
	kernel/zephyr/dpl/SemaphoreP_zephyr.c
	kernel/zephyr/dpl/SwiP_zephyr.c
	kernel/zephyr/dpl/QueueP_zephyr.c
  )

  # Required for on-chip flash support
  zephyr_library_sources_ifdef(CONFIG_SOC_FLASH_CC13XX_CC26XX source/ti/devices/cc13x4_cc26x4/driverlib/flash.c)

  # Required for IEEE 802.15.4 support
  zephyr_library_sources_ifdef(CONFIG_IEEE802154_CC13XX_CC26XX 
	  source/ti/devices/cc13x4_cc26x4/rf_patches/rf_patch_cpe_multi_protocol.c
	  source/ti/devices/cc13x4_cc26x4/rf_patches/rf_patch_cpe_ieee_802_15_4.c
	  source/ti/devices/cc13x4_cc26x4/driverlib/rfc.c
  )

  # Required for IEEE 802.15.4g support
  zephyr_library_sources_ifdef(CONFIG_IEEE802154_CC13XX_CC26XX_SUB_GHZ 
	  source/ti/devices/cc13x4_cc26x4/rf_patches/rf_patch_cpe_multi_protocol.c
	  source/ti/devices/cc13x4_cc26x4/driverlib/rfc.c
  )

  # Required for BLE support
  zephyr_library_sources_ifdef(CONFIG_BLE_CC13XX_CC26XX
          source/ti/devices/cc13x4_cc26x4/rf_patches/rf_patch_cpe_bt5.c
          source/ti/devices/cc13x4_cc26x4/rf_patches/rf_patch_cpe_multi_protocol.c
          source/ti/devices/cc13x4_cc26x4/rf_patches/rf_patch_cpe_multi_bt5_coex.c
          source/ti/devices/cc13x4_cc26x4/driverlib/rfc.c
  )

  zephyr_library_sources_ifdef(CONFIG_ADC_CC13XX_CC26XX source/ti/devices/cc13x4_cc26x4/driverlib/aux_adc.c)
endif()
