# Contributing to ARA 2617

Thank you for improving this local-first, trilingual (EN/PT/ES) Earth Cartographer · Forests agent.

## Principles
- **Local-first:** the core page must keep working from `index.html` without an account, server, tracking, or network dependency; map notes stay on the device.
- **Trilingual parity:** every user-facing string, README change, guide section, legend, and scenario must be updated in English, Português (pt-BR), and Español in the same change.
- **Cartographic honesty:** date every layer, state sources and uncertainty, distinguish survey from satellite interpretation, and generalise sensitive locations.

## Before you submit
1. Open `index.html` locally and switch through EN, PT, and ES, checking legends and symbols in each language.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

3. Keep commits small and descriptive, and update `CHANGELOG.md` for user-visible changes.
4. Do not add analytics, remote fonts, tile servers, or third-party scripts without discussing the local-first impact first.
