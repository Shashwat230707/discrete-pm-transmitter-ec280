# Direct PM Transmitter Using Discrete Components (EC280)

A four-stage discrete-component Narrowband Phase Modulation (NBPM) transmitter operating around a **100 kHz** carrier using `2N2222` BJTs and passive LC networks, developed for NITK Surathkal's **EC280 (Electrical Circuits and Systems)** mini-project.

Team: Shashwat Samridh Gupta, Nissim Bansal, Mandar Ranade  
Guide: Dr. Ashvini Chaturvedi

## Why NBPM & Wired Testing
- An initial NBFM plan was shifted to NBPM after discrete low-drift integration proved impractical without ICs.
- To keep things practical in the lab, we used a wired output instead of an antenna and spent our time testing each stage.

## Architecture (9 V Supply)
1. **Audio Pre-Amplifier (Stage 1):** Common-emitter `2N2222` stage for the CZN-15E electret mic module (~60 V/V calculated midband gain; 57.3–66.4 V/V observed across bench tests).
2. **Carrier Buffer (Stage 2):** Emitter follower isolating a 100 kHz carrier source from tank loading.
3. **Phase Modulator (Stage 3):** Reverse-biased diode (`1N4148` on breadboard; `DVAR` model in LTspice) coupled to a parallel LC tank (`10 mH`, `120 pF`, `56 pF`) to produce phase shifts and 1 kHz sidebands.
4. **Output Buffer (Stage 4):** Emitter follower isolating the tank node before output measurement.

## Simulation & Hardware Takeaways
- **Spectrum:** LTspice FFTs show the 100 kHz carrier with sidebands spaced at multiples of the 1 kHz tone; oscilloscope captures confirm ~100 kHz operation.
- **Real-world caveats:** `1N4148` was used on the breadboard instead of an SMD varactor (`BB135`), stray breadboard capacitance affected pF-scale tank tuning, high test amplitudes caused clipping, and the lab spectrum analyzer was unavailable during testing.
- **Bonus Receiver Simulation:** Exploratory LTspice models for a `CD4046B` PLL demodulator and `LM386` audio stage (run separately due to solver time-step constraints).
