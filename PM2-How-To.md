# Running HomeBridge with PM2
Instead of running HomeBridge using SystemD, it is also possible to use a different process manager, like the excellent PM2.

Like SystemD, this allows you to run the process as a local user, but it makes the interactions easier.

# Installation
- First, install the PM2 Process Manager: `sudo npm -g install pm2`

- Then, make sure Homebridge is no longer running, and ensure you are in a session as the user running homebridge (homebridge on my system): `sudo -i -u homebridge`
- Run the PM2 startup command, which will generate a command line for you:  `pm2 startup`.
- Copy the generated command line, and execute it as a user with sudo permissions
- Finally, start homebridge using PM2:
  - `sudo -i -u homebridge`
  - pm2 start homebridge


