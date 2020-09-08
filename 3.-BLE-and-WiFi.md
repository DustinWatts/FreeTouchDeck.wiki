# BLE and WiFi

On startup BLE and WiFi are enabled. BLE is used to communicate with the computer to send keystrokes. WiFi is used only for the configurator. Although the webserver is initialized, it is not yet started.

When you go to the configurator through the "settings" menu on the FreeTouchDeck, first BLE is disabled:

`btStop();`<br/>
`esp_bt_controller_disable();`<br/> 
`esp_bt_controller_deinit();`<br/>
`esp_bt_controller_mem_release(ESP_BT_MODE_IDLE);`

and then the webserver is started:

`server.begin();`