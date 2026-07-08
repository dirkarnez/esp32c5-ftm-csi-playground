idf_component_register(SRCS 
    "main.c"
    PRIV_REQUIRES esp_driver_uart esp_driver_usb_serial_jtag esp_usb_cdc_rom_console mbedtls nvs_flash wpa_supplicant esp_timer esp_wifi
    INCLUDE_DIRS ".")
# PRIV_REQUIRES esp_wifi esp_netif mqtt nvs_flash esp_timer
