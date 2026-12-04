# Gateway configuration lives in the gateway repository

This app's nginx route (`config/services.d/`) and PM2 definition (`pm2.d/`) are owned by the gateway
repository, which deploys them. This repository's deploy builds the app and ends with
`/Users/xuzhi/prod/gateway/scripts/reload-app.sh <name>`; change routes, ports or PM2 settings with a gateway
commit. See the gateway's AGENTS.md, "Ownership and Runtime Rules".
