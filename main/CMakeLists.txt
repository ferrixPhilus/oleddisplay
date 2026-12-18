
idf_component_register(SRCS "main.c"
                       REQUIRES "spi_flash"
                       PRIV_REQUIRES "spi_flash" "esp_driver_i2c" "esp_lcd")
