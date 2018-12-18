### Lets Encrypt via Lego and CloudFlare DNS:

This will automatically provision a Lets Encrypt SSL certificate that can be shared across every service through container volume mounts. The current setup assumes a domain name using [CloudFlare](https://cloudflare.com)'s DNS.

[Lego offers other DNS providers, too](https://github.com/xenolf/lego/tree/master/providers/dns). The best way to figure out how to use each provider would be to look through the [Godoc formatted documentation](https://godoc.org/github.com/xenolf/lego).

    # 
    # Fill out everything with a REPLACE_ME                    
    # Change the challenge method if using different stuff
    #
    
    docker run --rm \
    -v $HOME/.config/lego:/.lego \
    -e CLOUDFLARE_EMAIL="REPLACE_ME@example.com" \
    -e CLOUDFLARE_API_KEY="REPLACE_ME" \
    keyglitch/arm-storage:lego \
    --email="REPLACE_ME@example.com" \
    --domains="REPLACE_ME.example.com" \
    --dns="cloudflare" \
    --dns-resolvers="8.8.8.8" \
    --dns-resolvers="8.8.4.4" \
    -a \
    run \
    
### Handling Lets Encrypt certificate renewals

    # Basically all of the above, but with renew and --days 60 added.

    echo -e '#!/bin/bash\ndocker run --rm \
    -v $HOME/.config/lego:/.lego \
    -e CLOUDFLARE_EMAIL="REPLACE_ME@example.com" \
    -e CLOUDFLARE_API_KEY="REPLACE_ME" \
    keyglitch/arm-storage:lego \
    --email="REPLACE_ME@example.com" \
    --domains="REPLACE_ME.example.com" \
    --dns="cloudflare" \
    --dns-resolvers="8.8.8.8" \
    --dns-resolvers="8.8.4.4" \
    -a \
    renew \
    --days=60
    ' | sudo tee /usr/local/bin/lego-renewal.sh
    chmod +x /usr/local/bin/lego-renewal.sh
    echo '@weekly odroid /usr/local/bin/lego-renewal.sh' | sudo tee /etc/cron.d/lego-ssl