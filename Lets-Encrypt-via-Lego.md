### Lets Encrypt via Lego:
        
    # ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ #
    # Fill out everything with a REPLACE_ME                     #
    # Change the challenge method if using different stuff      #
    # ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ #
    
    docker run --rm \
    -v $HOME/.config/lego:/.lego \
    -e CLOUDFLARE_EMAIL="REPLACE_ME@example.com" \
    -e CLOUDFLARE_API_KEY="REPLACE_ME" \
    keyglitch/lego-arm \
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
    keyglitch/lego-arm \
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