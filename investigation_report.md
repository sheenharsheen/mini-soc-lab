# Investigation Report

## Incident: SSH Brute-Force Simulation

Multiple failed SSH login attempts were simulated using incorrect credentials.

### Detection:
- Wireshark filter: tcp.port == 22
- Log analysis: /var/log/auth.log

### Observation:
Repeated authentication attempts were detected.
Encrypted SSHv2 traffic was observed.
Failed password entries were logged.

### Mitigation Recommendations:
- Disable root login
- Use SSH key-based authentication
- Enforce strong passwords
- Implement Fail2Ban

