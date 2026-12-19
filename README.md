# ✈️ Decision Telemetry Dashboard

An interactive **Streamlit** dashboard for analyzing recorded flight sensor telemetry and identifying a single, clear **Return-to-Base (RTH)** decision point based on remaining energy reserve, distance from home, and battery voltage.

## Features

- **Sample Flight Data Generator (`generate_sample_flight_data`):** Generates a realistic 600-second sample dataset including climb, cruise, descent, mid-flight headwind, voltage sag, and motor heating.
- **Custom CSV Upload:** Upload your own flight logs from the sidebar for instant analysis.
- **Signal Smoothing & Derived Metrics (`prepare_telemetry_df`):** Computes vertical speed, instantaneous power (W), and moving-average smoothed voltage and energy trends.
- **RTH Decision Engine (`evaluate_rth_decision`):** Triggers a single RTH decision when smoothed remaining energy drops below the safe return threshold plus reserve margin, *or* voltage falls below the minimum limit.
- **3-Panel Aligned Telemetry Chart (`build_telemetry_figure`):** Aligns Energy, Voltage, and Altitude/Distance charts vertically and marks the decision timestamp across all panels.
- **PNG Export & Table Preview:** Download the generated chart as a high-resolution PNG and inspect the processed data table.

## Requirements

- Python 3.10+
- `streamlit`, `pandas`, `numpy`, `matplotlib`

To install:

```bash
pip install streamlit pandas numpy matplotlib
```

## Usage

Save the file as `app.py` and run:

```bash
streamlit run app.py
```

### Sidebar Parameters

- **Minimum Pack Voltage (V):** Lower voltage limit that triggers RTH (default: `21.3 V`).
- **Return Reserve Margin (%):** Safety reserve added to estimated return energy (default: `12.0%`).
- **Estimated Return Speed (m/s):** Speed used to calculate return flight time (default: `14.0 m/s`).
- **Smoothing Window (samples):** Moving-average smoothing window for voltage and energy trends (default: `7`).

## Expected CSV Columns

If you want to upload your own data, your file must include the following columns:
`time_s`, `altitude_m`, `ground_speed_mps`, `distance_from_home_m`, `pack_voltage_v`, `current_a`, `remaining_energy_pct`

## License

This project is licensed under the [MIT License](LICENSE).
