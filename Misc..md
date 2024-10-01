-----
# Securing SSH
**`STEPS:`**

1. `sudo nano /etc/ssh/sshd_config`

2. Look for the line that says: `PermitRootLogin yes`

3. Change it to: `PermitRootLogin no`

4. Restart SSH Services

5. Check the status of SSH