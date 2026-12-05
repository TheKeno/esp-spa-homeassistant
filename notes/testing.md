# Testing

- Home Assistant's test plugin needs Linux (`fcntl`); the owner's PC runs Linux since 2026-12, so tests
  run natively. Venv: `~/.venvs/esp-spa-ha` (system Python 3.14, same as CI), with
  `pytest-homeassistant-custom-component`.
- Recreate: `python3.14 -m venv ~/.venvs/esp-spa-ha` then
  `~/.venvs/esp-spa-ha/bin/pip install -r requirements_test.txt`.
- The tests mock the module with `aioclient_mock` (`tests/conftest.py`); change the `status` fixture
  and call `entry.runtime_data.async_refresh()` to simulate the spa.
- Real-hardware test: waits for the install at the owners' house (firmware repo roadmap).
