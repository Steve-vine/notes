---
id: 01M9J8AGJNP43T4E44XVHK0HR6
created: 2026-12-11T09:53:04.597725Z
updated: 2026-12-11T09:53:04.597725Z
type: memo
title: Install Twingate on Ubuntu
tech:
- twingate
---
1. Become root and install the prerequisites
```
sudo -i
```
```
export DEBIAN_FRONTEND=noninteractive
```
```
apt update && apt install -y curl
```

2. Set the credentials in your shell
```
export TWINGATE_ACCESS_TOKEN='<|access-token|>'
```
```
export TWINGATE_REFRESH_TOKEN='<|refresh-token|>'
```
Use single quotes so the shell doesn't touch any special characters in the tokens.

3. Run Twingate's installer
```
curl -sSL https://binaries.twingate.com/connector/setup.sh | \
TWINGATE_ACCESS_TOKEN="$TWINGATE_ACCESS_TOKEN" \
TWINGATE_REFRESH_TOKEN="$TWINGATE_REFRESH_TOKEN" \
TWINGATE_NETWORK="moneypenny" \
TWINGATE_LABEL_DEPLOYED_BY="linux-network-bstrproduction-zone-zonea" \
bash
```
This adds Twingate's apt repo, installs twingate-connector, writes the tokens to /etc/twingate/connector.conf and starts the service. The label matches what
the composition would have set.

4. Fix ownership and restart
The composition does this because the service sometimes fails on permissions after install:
```
chown -R twingate:twingate /etc/twingate /var/lib/twingate /var/log/twingate 2>/dev/null
```
```
systemctl daemon-reload
```
```
systemctl restart twingate-connector
```

5. Check it's working
```
systemctl status twingate-connector --no-pager
```
```
journalctl -u twingate-connector -n 30 --no-pager
```
The connector should show as connected under network-bstrproduction in the Twingate admin console. If the logs show authentication errors, the tokens are
stale: regenerate them for that connector in the console and repeat steps 2–4.

6. Optional: set up the weekly auto-update the composition adds
```
cat > /usr/local/bin/update-twingate-connector <<'EOF'
```
```
#!/bin/bash
```
```
export DEBIAN_FRONTEND=noninteractive
```
```
exec >> /var/log/twingate-update.log 2>&1
```
```
echo "$(date): updating"
```
```
apt update && apt install -yq twingate-connector && systemctl restart twingate-connector
```
```
EOF
```
```
chmod +x /usr/local/bin/update-twingate-connector
```
```
echo '0 3 * * 0 root /usr/local/bin/update-twingate-connector' > /etc/cron.d/twingate-updates
```
0 means Sunday at 03:00, which is the day the composition intended for zone A.
```
chmod 644 /etc/cron.d/twingate-updates
```

7. Clean up
```
unset TWINGATE_ACCESS_TOKEN TWINGATE_REFRESH_TOKEN
```
```
history -c
```
This keeps the tokens out of root's shell history. The installed copy in /etc/twingate/connector.conf is the one the service uses.