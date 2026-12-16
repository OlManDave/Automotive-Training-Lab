# Lesson 5 · 3D Cooling System Lab

[Open the 3D Cooling System Lab](https://olmandave.github.io/Automotive-Training-Lab/3d-basic-cooling-system/) in a desktop browser with WebGL 2. The lesson runs in the browser without a Unity installation.

## Explore the system

- Choose **Cold start** and enable **Flow**. Follow the heater return to the three-way fitting on the lower radiator hose. Choose **Warm engine** to see flow through the radiator.
- Select **Thermostat** and compare **Cold**, **Half open** and **Hot**. Choose **Live** to return to the current simulation.
- Select any of the 12 assemblies on the model or in the component list. Use **Exploded view** and **Individual parts** to inspect the assembly. **Full system** restores the previous camera view.
- Open **Controls** to change driving conditions. Under **Faults**, select a fault and inspect the affected assembly.

This is a representative teaching model. The layout and readings are illustrative.

## Hosting

This directory holds the exported Unity web player. Keep `index.html`, the JavaScript loader and the three compressed `.unityweb` files together. The loader supports gzip decompression in the browser. The version in the page's asset URLs changes when the build changes.

For local testing, serve the repository over HTTP and open `/3d-basic-cooling-system/`. The page includes links to the lesson list and the site's usage terms.
