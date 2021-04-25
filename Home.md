Install sysprep:
1. Copy "sysprep.service" unit file to "/etc/systemd/system/".
2. Copy binary file "sysprep" to "/root/" directory. (https://alikcey.jfrog.io/artifactory/default-generic-local/sysprep)
3. Run: systemctl daemon-reload
4. Run: systemctl enable sysprep.service
5. That's all.