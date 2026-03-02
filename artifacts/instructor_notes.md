# IR-DA-01 Instructor Notes

Expected findings:
- Dominant source: 10.10.50.30
- Automation indicator: sqlmap/1.7.2
- Representative URIs: /wp-login.php, /?id=1 UNION SELECT..., /api/v1/export?file=../../../../etc/passwd

Flags:
- ORYX{IRDA01_SRCIP_10.10.50.30}
- ORYX{IRDA01_UA_SQLMAP}
- ORYX{IRDA01_PCAP_HTTP_80}

Deployment validation:
- On web01, verify seeded logs exist and are large: `ls -lh /var/log/nginx/access.log /var/log/nginx/error.log`
- Marker file used for idempotency: `/opt/oryxyber/.seeded_nginx_logs_v1_4`

