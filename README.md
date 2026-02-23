# 7-Netdata-Monitoring
🚀 Task 7 – Netdata Monitoring Using Docker

This project demonstrates how to deploy and use Netdata, a real-time performance monitoring tool, to track system metrics such as CPU, memory, disk I/O, network activity, and Docker container usage.

📌 Overview

Netdata provides live, interactive charts for monitoring system performance.
In this task, Netdata is deployed using Docker and accessed through a web-based dashboard.

The repository includes required screenshots as proof of successful setup.

🛠 How to Run Netdata

Run the Netdata container:

docker run -d --name=netdata -p 19999:19999 netdata/netdata

Check if it’s running:

docker ps
🌐 Access the Monitoring Dashboard

After the container is running, open:

👉 http://localhost:19999

You can monitor:

🧠 CPU usage

🟩 Memory consumption

💽 Disk read/write

🌐 Network upload/download

🐳 Docker container metrics

⚠️ System alerts

📂 Repository Includes

🖼 Netdata dashboard screenshot

🖼 Docker container status screenshot

These screenshots verify that Netdata is running successfully.

🛑 Stopping or Removing Netdata

Stop the container:

docker stop netdata

Remove the container:

docker rm netdata
🎯 Outcome

Through this task, real-time system monitoring was successfully implemented using Netdata.
It demonstrates basic DevOps monitoring practices and provides experience with Docker-based deployments.