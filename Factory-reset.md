# Scope
There are a few reasons why the FPV Combat controller board might need a low level factory reset, after FW upgrade, misconfiguration, to fix strange behaviors or just to make sure you start from a fresh installation.
This section will guide you through the required steps and applies to all FPVC controller's versions.

# Procedure
1. power OFF board (if powered)
2. disconnect: all GUNS
3. install a wire jumper between sensor's signal  and GND (port 1 if multiple ports are available)
4. power ON the board and wait approximately 20s (blinking sequence will repeat a couple of times)
5. power OFF
6. remove the jumper and power ON the board

<img width="833" height="488" alt="FPVC_V2 6_Factory reset" src="https://github.com/user-attachments/assets/08df8f76-165d-46d2-8e2c-d2939586138e" />
