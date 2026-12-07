---
title: "Industrial Automation Projects"
layout: single
permalink: /industrial-automation/
author_profile: true
---

## 📊 Screw Fastening Monitor: Smart-Factory Line Dashboard & Bit-Life Prediction
🔗 [GitHub Repo](https://github.com/oscar10408/screw-fastening-monitor) &nbsp;&nbsp;🏭 Industry Project @ Foxconn (FII USA)

<div class="project-images">
<a href="https://github.com/oscar10408/screw-fastening-monitor" target="_blank">
    <img src="../assets/images/sfm-line-view.png" alt="Line status" class="project-img">
</a>
</div>
<p class="caption">Line status: a 3D view of the five stations with live pass rates, shift throughput against target, and the next screwdriver bits due for replacement.</p>

<div style="display:flex; gap:12px; align-items:flex-start; flex-wrap:wrap; justify-content:center; margin:1em auto;">
<a href="https://github.com/oscar10408/screw-fastening-monitor" target="_blank" style="flex:7 1 250px;">
    <img src="../assets/images/sfm-screw-map.png" alt="Screw map inside a machine" class="project-img" style="width:100%; max-width:none; height:auto; max-height:none;">
</a>
<a href="https://github.com/oscar10408/screw-fastening-monitor" target="_blank" style="flex:3 1 250px;">
    <img src="../assets/images/sfm-ng-heatmap.png" alt="NG Rate Heatmap" class="project-img" style="width:100%; max-width:none; height:auto; max-height:none;">
</a>
</div>
<p class="caption">Left: inside a machine, every screw position on the board is colored by its NG rate, with NG reasons and the hourly trend.<br>
Right: the hottest positions (S1-5 to S1-8) are all tightened by Driver 4, the bit the dashboard flags as past its planned life.</p>

**Description**  
A real-time smart-factory dashboard, deployed on a production line, that turns raw logs from five screw-fastening machines (two screw gantries and three cobots) into a live line view, shift throughput, NG hot spots, and a wear prediction for every screwdriver bit, so engineers can replace bits before they cause defective boards.  

- Shows the whole line on one TV screen: each station's pass rate and status (Normal / Watch / Check / Act now), shift throughput against the UPH target, running time, and a plain-English reason for every alert  
- Predicts each screwdriver bit's remaining life and replacement date from its smoothed NG trend against cumulative screws, with per-driver thresholds and a confidence score, plus planned-replacement and short-term failure checks added after back-testing showed that bits often fail without warning  
- Pinpoints defects down to the single screw with a board map colored by NG rate, a position × hour heatmap, production events, and serial-number lookup across machines  
- Collects and cleans per-screw logs from five machine PCs (positioning steps, cobot pre-run rounds, rework re-hits, barcode read failures), and ships a one-command simulation so anyone can run the full system without factory access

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
