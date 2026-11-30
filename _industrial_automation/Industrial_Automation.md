---
title: "Industrial Automation Projects"
layout: single
permalink: /industrial-automation/
author_profile: true
---

## 📊 Screw Fastening Monitor: Real-Time Pass Rate & Bit-Life Prediction Dashboard
🔗 [GitHub Repo](https://github.com/oscar10408/screw-fastening-monitor) &nbsp;&nbsp;🏭 Industry Project @ Foxconn (FII USA)

<div class="project-images">
<a href="https://github.com/oscar10408/screw-fastening-monitor" target="_blank">
    <img src="../assets/images/sfm-line-status.png" alt="Line status" class="project-img">
</a>
</div>
<p class="caption">Line status: each machine gets a pass-rate gauge, a clear status, and the reason behind every alert.</p>

<div style="display:flex; gap:12px; align-items:flex-start; flex-wrap:wrap; margin:1em 0;">
<a href="https://github.com/oscar10408/screw-fastening-monitor" target="_blank" style="flex:7 1 400px;">
    <img src="../assets/images/sfm-bit-health.png" alt="Screw Bit Health" class="project-img" style="width:100%; max-width:none; height:auto; max-height:none;">
</a>
<a href="https://github.com/oscar10408/screw-fastening-monitor" target="_blank" style="flex:3 1 190px;">
    <img src="../assets/images/sfm-heatmap.png" alt="NG Rate Heatmap" class="project-img" style="width:100%; max-width:none; height:auto; max-height:none;">
</a>
</div>
<p class="caption">Left: each screwdriver's remaining life and replacement date, predicted from its own NG trend.<br>
Right: the hottest positions (S1-6, S1-7, S1-17, S1-18) all belong to the one driver the bit-health table flags as worn.</p>

**Description**  
A real-time dashboard, deployed on a production line, that turns raw logs from automated screw-fastening machines into line-wide pass rates, NG hot spots, and a wear prediction for every screwdriver bit, so engineers can replace bits before they cause defective boards.  
The public repo runs entirely on synthetic data: one command generates realistic machine logs and launches the full system, so anyone can try it without factory access.

- Shows every machine's fasten pass rate in real time, with a clear status (Normal / Watch / Engineering Check) and a plain-English reason for every alert  
- Predicts each screwdriver bit's remaining life and replacement date from its smoothed NG trend against cumulative screws, with per-driver thresholds, a confidence score, and a short-term check for sudden bit failure, added after back-testing showed that bits often break without warning  
- Pinpoints NG hot spots by screw position and hour, and adds torque by board and serial-number lookup across machines, so engineers can trace a defect to the exact position and driver  
- Collects and cleans per-screw logs from multiple machine PCs (angle-only steps, rework re-hits, barcode read failures), and ships a one-command simulation mode so anyone can run the full system without factory access

---

## 🔩 Smart Torque Data Pipeline: Real-Time Screw Station Data Collection
🔗 [GitHub Repo](https://github.com/oscar10408/smart-torque-logger) &nbsp;&nbsp;🏭 Industry Project @ Foxconn (FII USA)

<div class="project-images">
<a href="https://github.com/oscar10408/smart-torque-logger" target="_blank">
    <img src="../assets/images/smart-torque-pipeline.png" alt="Smart Torque Data Pipeline" class="project-img">
</a>
</div>

**Description**  
A production data pipeline that captures every screw-tightening event from an industrial smart torque controller and links it to the product being assembled, which gives the factory a complete, traceable quality record for each board.  
It turns a vendor's raw Modbus client script into a click-to-run Windows application that runs on the shop floor without needing Python installed.

- Streams tightening records (torque, angle, result, timestamps) continuously from the ATX/ASAHI controller over Modbus TCP and normalizes raw register values into engineering units  
- Solves the missing-serial-number problem by pairing each tightening record with the latest scanned product SN on the same host, filtering barcodes by prefix and carrying the SN through NG re-tightens  
- Packages the logger as a standalone executable that saves data locally, so production operators can deploy it with no setup  
- Designed for enterprise data security review (internal IT, Central IT, and the customer), with a documented data flow and a planned SPC layer for torque process monitoring

---
