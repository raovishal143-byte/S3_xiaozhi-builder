# Hey Max TFLite Micro dependency validation

Source branch: `raovishal143-byte/xiaozhi-esp32:hey-max-ai-integration`

Source commits under validation:
- `a2cf0d7fc79cb8278b99dd2e74bcaecf58ae92a1`: add conditional Espressif TFLite Micro 1.4.4 dependency for the Hey Max ESP32-S3 board.
- `b6b2382c19af45f1ac837732b5c7810e2c6b5eea`: link the component only in the Hey Max board build.

This build verifies that the component resolves and the firmware still compiles under ESP-IDF 6.0.2. It does not yet indicate that the trained wake-word model is integrated or running.