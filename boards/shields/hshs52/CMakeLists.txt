# ZMK v0.3's peripheral_status.c picks balloon or mountain at startup.
# Redirect only the external balloon image reference to the stock mountain
# descriptor in art.c. Leave the battery and connection widgets unchanged.
if(CONFIG_NICE_VIEW_WIDGET_STATUS AND NOT CONFIG_ZMK_SPLIT_ROLE_CENTRAL)
  message(STATUS "HSHS52 nice!View: mountains only")
  target_link_options(zephyr_interface INTERFACE "-Wl,--wrap=balloon" "-Wl,--defsym=__wrap_balloon=mountain")
endif()
