if(CONFIG_HAS_CC13X2_CC26X2_SDK OR CONFIG_HAS_CC13X2X7_CC26X2X7_SDK)
  if(CONFIG_SOC_CC1312R OR CONFIG_SOC_CC1352R OR CONFIG_SOC_CC1352P)
    zephyr_compile_definitions(DeviceFamily_CC13X2 ${COMPILER})
  elseif(CONFIG_SOC_CC2652R OR CONFIG_SOC_CC2652P)
    zephyr_compile_definitions(DeviceFamily_CC26X2 ${COMPILER})
  elseif(CONFIG_SOC_CC1352R7 OR CONFIG_SOC_CC1352P7)
    zephyr_compile_definitions(DeviceFamily_CC13X2X7 ${COMPILER})
  elseif(CONFIG_SOC_CC2652R7 OR CONFIG_SOC_CC2652P7)
    zephyr_compile_definitions(DeviceFamily_CC26X2X7 ${COMPILER})
  endif()

  if(CONFIG_HAS_CC13X2_CC26X2_SDK)
    set(TI_DEVICE_DIR source/ti/devices/cc13x2_cc26x2)
  else()
    set(TI_DEVICE_DIR source/ti/devices/cc13x2x7_cc26x2x7)
  endif()

  zephyr_include_directories(
	  .
	  source
	  ${TI_DEVICE_DIR}
  )

  zephyr_library()
  zephyr_library_sources(
	# device driverlib files
	${TI_DEVICE_DIR}/driverlib/setup.c
	${TI_DEVICE_DIR}/driverlib/chipinfo.c
	${TI_DEVICE_DIR}/driverlib/aux_sysif.c
	${TI_DEVICE_DIR}/driverlib/prcm.c
	${TI_DEVICE_DIR}/driverlib/osc.c
	${TI_DEVICE_DIR}/driverlib/cpu.c
	${TI_DEVICE_DIR}/driverlib/sys_ctrl.c

	# PM
	source/ti/drivers/power/PowerCC26X2.c
	source/ti/drivers/power/PowerCC26X2_helpers.c
	source/ti/drivers/power/PowerCC26X2_calibrateRCOSC.c
	source/ti/drivers/power/PowerCC26X2_calibrateRCOSC_helpers.c
	source/ti/drivers/utils/List.c
	source/ti/drivers/rf/RFCC26X2_multiMode.c

	# DPL
	kernel/zephyr/dpl/config.c
	kernel/zephyr/dpl/ClockP_zephyr.c
	kernel/zephyr/dpl/HwiP_zephyr.c
	kernel/zephyr/dpl/SemaphoreP_zephyr.c
	kernel/zephyr/dpl/SwiP_zephyr.c
	kernel/zephyr/dpl/QueueP_zephyr.c
  )

  # Required for on-chip flash support
  zephyr_library_sources_ifdef(CONFIG_SOC_FLASH_CC13XX_CC26XX ${TI_DEVICE_DIR}/driverlib/flash.c)

  # Required for IEEE 802.15.4 support
  zephyr_library_sources_ifdef(CONFIG_IEEE802154_CC13XX_CC26XX
	  ${TI_DEVICE_DIR}/rf_patches/rf_patch_cpe_multi_protocol.c
	  ${TI_DEVICE_DIR}/rf_patches/rf_patch_cpe_ieee_802_15_4.c
	  ${TI_DEVICE_DIR}/driverlib/rfc.c
  )

  # Required for IEEE 802.15.4g support
  zephyr_library_sources_ifdef(CONFIG_IEEE802154_CC13XX_CC26XX_SUB_GHZ
	  ${TI_DEVICE_DIR}/rf_patches/rf_patch_cpe_multi_protocol.c
	  ${TI_DEVICE_DIR}/driverlib/rfc.c
  )

  # Required for BLE support
  zephyr_library_sources_ifdef(CONFIG_BLE_CC13XX_CC26XX
          ${TI_DEVICE_DIR}/rf_patches/rf_patch_cpe_bt5.c
          ${TI_DEVICE_DIR}/rf_patches/rf_patch_cpe_multi_protocol.c
          ${TI_DEVICE_DIR}/rf_patches/rf_patch_cpe_multi_bt5_coex.c
          ${TI_DEVICE_DIR}/driverlib/rfc.c
  )

  zephyr_library_sources_ifdef(CONFIG_ADC_CC13XX_CC26XX ${TI_DEVICE_DIR}/driverlib/aux_adc.c)

  # Required for AES crypto accelerator (AESWriteToKeyStore and AESReset are not in ROM)
  zephyr_library_sources_ifdef(CONFIG_CRYPTO_CC13XX_CC26XX ${TI_DEVICE_DIR}/driverlib/aes.c)
endif()
