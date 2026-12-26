Cloudflared
===========

Cloudfared is the daemon for running cloudflare tunnels, it's used to remote access services without opening ports into the network as well as WAF/CDN services.

Setup
-----

Cloudflared has been installed manually without a package manager, this is because the only source is an unoffcial repo that although trusted by the community is unlikely to get the latest updates on cloudflares release schedule.

Check what the latest version of cloudflared is `here <https://github.com/kjake/cloudflared/releases/latest>`__

Install the binary
------------------

ssh into the opnsense router press 8 and then hit enter

Press 8 and enter to get the shell::

  # Create the directory for the binary
  mkdir -p /usr/local/bin

  # download the latest FreeBSD binary
  fetch -o /usr/local/bin/cloudflared https://github.com/kjake/cloudflared/releases/download/<version>/cloudflared-freebsd14-amd64

  # Correct the binary version
  chmod +x /usr/loca/bin/cloudflared

  # Verify the version downloaded
  cloudflared --version

Configure the tunnel
^^^^^^^^^^^^^^^^^^^^

Cloudflared is setup on the Token-based configuration, which means the tunnel is configured via the cloudflare dashboared over creating tunnels via the cli tool, this is configured by doing the following

1. Open the Cloudflare Zero Trust Dashboard
2. Naviage to Networking > Tunnels
3. Create a new tunnel or select an existing one
4. Click Configure and copy the tunnel from the installation command

Configure the service
^^^^^^^^^^^^^^^^^^^^^

Create ``/usr/local/etc/rc.d/cloudflared``: ::

  #!/bin/sh

  # PROVIDE: cloudflared
  # REQUIRE: NETWORKING SERVERS
  # KEYWORD: shutdown
  
  . /etc/rc.subr
  
  name="cloudflared"
  rcvar="cloudflared_enable"
  logfile="/var/log/cloudflared.log"
  pidfile="/var/run/cloudflared.pid"
  procname="/usr/local/bin/cloudflared"
  
  load_rc_config $name
  
  : ${cloudflared_enable:="NO"}
  : ${cloudflared_mode:="tunnel"}
  
  # Load token from secure file
  if [ -f /usr/local/etc/cloudflared/token ]; then
      token=$(cat /usr/local/etc/cloudflared/token)
      command_args="${cloudflared_mode} --token ${token}"
  else
      command_args="${cloudflared_mode}"
  fi

  command="/usr/sbin/daemon"
  command_args="-o ${logfile} -p ${pidfile} -f ${procname} ${command_args}"
  
  run_rc_command "$1"

Set the permissions: ::

  chmod 755 /usr/local/etc/rc.d/cloudflared

Store the token securely: ::

  # Create directory
  mkdir -p /usr/local/etc/cloudflared

  # Store your tunnel token (replace with actual token)
  echo "Your-tunnetl-token-here" > /usr/local/etc/cloudflared/token

  # Secure the token file
  chmod 600 /usr/local/etc/cloudflared/token

Configure RC: ::

  mkdir -p /etc/rc.conf.d
  cat > /etc/rc.conf.d/cloudflared <<'EOF'
  cloudflared_enable="YES"
  cloudflared_mode="--no-autoupdate tunnel run --post-quantum"
  EOF

Start the Service
^^^^^^^^^^^^^^^^^ 
::

  # Start the service
  service cloudflared start

  # Check status
  service cloudflared status

  # View logs
  tail -f /var/log/cloudflared.log


Updating the tunnel:
--------------------

Stop the service by running ``service cloudflared stop`` then follow the install binary check the start the service.
