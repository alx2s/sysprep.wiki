Install sysprep:
1. Copy "sysprep.service" unit file to "/etc/systemd/system/".
2. Copy binary file "sysprep" to "/root/" directory.
3. Run: systemctl daemon-reload
4. Run: systemctl enable sysprep.service
5. That's all.